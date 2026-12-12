# Plataforma de Microservicios para Comercio Electrónico (`03-products-launcher`)

## 1. Descripción del Proyecto

Este repositorio (`03-products-launcher`) actúa como el orquestador central de una arquitectura de microservicios para un sistema de comercio electrónico construido con **NestJS** (v12) y **Node.js** (v22).

El proyecto consolida múltiples microservicios desacoplados mediante **Git Submodules**, permitiendo:
- Desarrollo local unificado mediante **Docker Compose** (`docker-compose.yml` y `docker-compose.prod.yml`).
- Construcción y publicación automatizada de imágenes Docker hacia **Amazon ECR** mediante **AWS CodeBuild** (`buildspec.yml` en cada microservicio).
- Despliegue en clústeres de **Kubernetes (Amazon EKS)** mediante un chart de **Helm** (`k8s/tienda`), exponiendo los puntos de entrada a través de un **Application Load Balancer (ALB)** administrado por **AWS Load Balancer Controller**.

La comunicación interna entre microservicios es síncrona (Request-Response) y orientada a eventos (Event-Driven) a través de un broker **NATS**, mientras que el tráfico externo entra por el **ALB Ingress** hacia el **API Gateway** (`client-gateway`) y el servicio de webhooks de pagos (`payments-ms`).

---

## 2. Arquitectura y Componentes

```mermaid
flowchart LR
    Client["Cliente / Frontend"] --> ALB["AWS Application Load Balancer (Ingress: tienda-ingress)"]
    Stripe["Stripe Webhooks"] --> ALB

    ALB -->|"/* -> :3000"| GW["client-gateway (NodePort :3000)"]
    ALB -->|"/payments/* -> :3000"| PAY["payments-webhook -> payments-ms (NodePort :3000)"]

    GW <-->|"NATS :4222"| NATS["NATS Server (ClusterIP :4222)"]
    PAY <-->|"NATS :4222"| NATS
    AUTH["auth-ms"] <-->|"NATS :4222"| NATS
    PROD["products-ms"] <-->|"NATS :4222"| NATS
    ORD["orders-ms"] <-->|"NATS :4222"| NATS

    AUTH --> Mongo[("MongoDB")]
    PROD --> SQLite[("SQLite")]
    ORD --> Postgres[("PostgreSQL")]
```

### Microservicios y Servicios de Infraestructura

- **NATS Server (`nats`)**:
  Broker de mensajería de alto rendimiento que conecta todos los microservicios.
  - En Docker Compose: imagen `nats:latest`, puertos `4222` (mensajería) y `8222` (monitoreo en desarrollo).
  - En Kubernetes: Deployment `nats` con Service `ClusterIP` en el puerto `4222` (`nats://nats`).

- **Client Gateway (`client-gateway`)**:
  API Gateway REST y punto único de entrada para las operaciones de negocio.
  - Prefijo global `/api` (excepto `GET /`, utilizado para health check).
  - Validación global de DTOs (`ValidationPipe` con `whitelist` y `forbidNonWhitelisted`) y manejo centralizado de excepciones RPC (`RpcCustomExceptionFilter`).
  - Rutas principales:
    - `GET /`: Health check (`HealthCheckController`).
    - `/api/auth`: `POST /register`, `POST /login`, `GET /verify` (protegido con `AuthGuard`).
    - `/api/products`: `POST /`, `GET /`, `GET /:id`, `PATCH /:id`, `DELETE /:id`.
    - `/api/orders`: `POST /`, `GET /`, `GET /id/:id`, `GET /:status`, `PATCH /:id`.
  - Puerto en desarrollo: `3000` (configurable vía `CLIENT_GATEWAY_PORT`). En Kubernetes: puerto `3000` con Service `NodePort`.

- **Microservicio de Autenticación (`auth-ms`)**:
  Microservicio puro sobre NATS encargado del registro, inicio de sesión y verificación de tokens JWT.
  - Persistencia: **MongoDB** mediante **Prisma ORM** (modelo `User`).
  - Puerto interno: `3004` en Docker Compose / `3000` en Kubernetes.

- **Microservicio de Productos (`products-ms`)**:
  Microservicio puro sobre NATS que administra el catálogo y disponibilidad de productos.
  - Persistencia: **SQLite** mediante **Prisma ORM** (modelo `Product`).
  - En producción (`dockerfile.prod`): ejecuta `npx prisma migrate deploy` antes de iniciar y utiliza la ruta `/usr/src/app/data/dev.db`.
  - Puerto interno: `3001` en Docker Compose / `3000` en Kubernetes.

- **Microservicio de Órdenes (`orders-ms`)**:
  Microservicio puro sobre NATS que gestiona el ciclo de vida de los pedidos (`PENDING`, `PAID`, `DELIVERED`, `CANCELLED`).
  - Valida productos y precios consultando a `products-ms`.
  - Solicita sesiones de pago a `payments-ms` mediante el patrón `create.payment.session`.
  - Escucha el evento `payment.succeeded` emitido por `payments-ms` para marcar la orden como pagada y registrar el recibo (`OrderReceipt`).
  - Persistencia: **PostgreSQL** mediante **Prisma ORM** (modelos `Order`, `OrderItem`, `OrderReceipt`). Ejecuta `npx prisma migrate deploy` automáticamente al iniciar.
  - Puerto interno: `3002` en Docker Compose / `3000` en Kubernetes.

- **Microservicio de Pagos (`payments-ms`)**:
  Aplicación híbrida (**HTTP + NATS**, con `rawBody: true` habilitado para verificación de firma de Stripe).
  - Endpoints HTTP expuestos (en Kubernetes a través del Service `payments-webhook` en el puerto `3000`):
    - `GET /`: Health check (`HealthCheckController`).
    - `POST /payments/webhook`: Recepción de webhooks de Stripe.
    - `GET /payments/success` y `GET /payments/cancel`: Rutas de retorno tras el checkout.
  - Emite el evento `payment.succeeded` hacia NATS al confirmarse un pago.
  - Puerto: `${PAYMENT_MS_PORT}` (`3003` por defecto) en Docker Compose / `3000` en Kubernetes.

- **Base de Datos de Órdenes Local (`orders-db`)**:
  Contenedor `postgres:16.2` incluido en `docker-compose.yml` para desarrollo local, mapeado al puerto `5433` del host (`ordersdb`).

---

## 3. Flujo de Trabajo

1. El cliente realiza peticiones HTTP al **ALB** (en AWS) o directamente a `client-gateway` (en local) bajo `/api/...`.
2. Para rutas protegidas, `client-gateway` valida el JWT enviando el token a `auth-ms` vía NATS.
3. Al crear una orden (`POST /api/orders`), `client-gateway` envía el mensaje a `orders-ms`.
4. `orders-ms` valida los productos con `products-ms`, persiste la orden en PostgreSQL y solicita a `payments-ms` una sesión de Stripe Checkout.
5. El usuario completa el pago en Stripe Checkout.
6. Stripe envía el evento webhook a `/payments/webhook` (enrutado en AWS por el ALB hacia el Service `payments-webhook`).
7. `payments-ms` verifica la firma del webhook y publica el evento `payment.succeeded` en NATS.
8. `orders-ms` procesa `payment.succeeded`, actualiza la orden a `PAID` y guarda el `OrderReceipt`.

---

## 4. Requisitos Previos

### Para Desarrollo Local
- **Git** (v2.20 o superior para manejo de submódulos).
- **Docker** y **Docker Compose** (v2).
- **Node.js** (v22 recomendado, v20+ mínimo) si se ejecutan comandos de NestJS o Prisma localmente.
- Cuenta de **Stripe** (clave secreta y signing secret del webhook).
- Instancia de **MongoDB** (por ejemplo, MongoDB Atlas) para `auth-ms`.

### Para Despliegue en Kubernetes y AWS
- **AWS CLI** configurado con permisos sobre ECR, EKS, IAM y CodeBuild.
- **kubectl** configurado contra el clúster EKS.
- **Helm** (v3) para instalar/actualizar el chart en `k8s/tienda`.
- **AWS Load Balancer Controller** instalado en el clúster para procesar el `Ingress` de tipo `alb`.
- Bases de datos gestionadas/externas para producción: **MongoDB** (`auth-ms`) y **PostgreSQL** (`orders-ms`, por ejemplo Neon o Amazon RDS).

---

## 5. Ejecución en Entorno Local (Docker Compose)

### Paso 1: Clonar el repositorio con submódulos

```bash
git clone --recurse-submodules <URL_DEL_REPOSITORIO>
cd 03-products-launcher
```

Si ya clonó el repositorio sin submódulos:
```bash
git submodule update --init --recursive
```

### Paso 2: Configurar variables de entorno

Copie la plantilla `.env.template` a `.env` en la raíz del proyecto:

```bash
# Linux / macOS
cp .env.template .env
```

```powershell
# Windows (PowerShell)
Copy-Item .env.template .env
```

Complete las variables en `.env`:

| Variable | Descripción | Ejemplo / Valor por defecto |
|---|---|---|
| `CLIENT_GATEWAY_PORT` | Puerto público de `client-gateway` | `3000` |
| `PAYMENT_MS_PORT` | Puerto público de `payments-ms` | `3003` |
| `STRIPE_SECRET` | Clave secreta de API de Stripe | `sk_test_...` |
| `STRIPE_CANCEL_URL` | URL de redirección al cancelar pago | `http://localhost:3003/payments/cancel` |
| `STRIPE_SUCCESS_URL` | URL de redirección tras pago exitoso | `http://localhost:3003/payments/success` |
| `STRIPE_ENDPOINT_SECRET` | Signing secret del webhook de Stripe | `whsec_...` |
| `AUTH_DATABASE_URL` | Cadena de conexión MongoDB para `auth-ms` | `mongodb+srv://<user>:<pass>@<cluster>.mongodb.net/<db>` |
| `JWT_SECRET` | Secreto para firma y verificación de JWT | `UnaClaveSecretaRobusta` |
| `ORDERS_DATABASE_URL` | Cadena PostgreSQL para `orders-ms` (usada en `docker-compose.prod.yml`) | `postgresql://<user>:<pass>@<host>:<port>/<db>` |

> **Nota:** La plantilla `.env.template` incluye `DATABASE_URL=` como referencia de MongoDB, pero `docker-compose.yml` y `docker-compose.prod.yml` leen específicamente `AUTH_DATABASE_URL` para `auth-ms`. Asegúrese de definir `AUTH_DATABASE_URL` en su `.env`. En modo desarrollo (`docker-compose.yml`), `orders-ms` se conecta automáticamente al contenedor local `orders-db`.

### Paso 3: Levantar los servicios en modo desarrollo

```bash
docker compose up --build
# O en segundo plano:
docker compose up -d --build
```

Servicios disponibles en local:
- **Client Gateway (API REST)**: `http://localhost:3000` (Health check en `GET /`, endpoints bajo `/api/...`)
- **Payments Webhook**: `http://localhost:3003` (`POST /payments/webhook`)
- **NATS Monitoring**: `http://localhost:8222`
- **PostgreSQL Orders (`orders-db`)**: `localhost:5433` (usuario `postgres`, contraseña `123456`, base `ordersdb`)

### Paso 4: Ejecutar modo producción local (opcional)

`docker-compose.prod.yml` utiliza los `dockerfile.prod` multi-stage y etiqueta las imágenes apuntando al registro de Amazon ECR:

```bash
docker compose -f docker-compose.prod.yml up --build
```

Para detener y limpiar contenedores (y volúmenes):
```bash
docker compose down
# Con eliminación de volúmenes:
docker compose down -v
```

---

## 6. Construcción de Imágenes y CI/CD en AWS (CodeBuild + ECR)

Cada uno de los cinco microservicios (`auth-ms`, `client-gateway`, `orders-ms`, `payments-ms`, `products-ms`) incluye:
- `dockerfile.prod`: Imagen multi-stage basada en `node:22-alpine` (`deps` -> `build` -> `prod`), ejecutándose como usuario no root (`USER node`) con `NODE_ENV=production`.
- `buildspec.yml`: Definición de pipeline para **AWS CodeBuild** (`version: 0.2`) configurado en la región `us-east-2` con el registro ECR `035262716179.dkr.ecr.us-east-2.amazonaws.com`.

Flujo ejecutado por cada `buildspec.yml`:
1. **`pre_build`**: Autenticación en Amazon ECR (`aws ecr get-login-password --region us-east-2 | docker login ...`).
2. **`build`**: Construcción de la imagen de producción con `docker build -f dockerfile.prod -t $ECR/image-registry/<servicio>:latest .`.
3. **`post_build`**: Verifica que la compilación haya sido exitosa (`$CODEBUILD_BUILD_SUCCEEDING = "1"`) y publica la imagen en `$ECR/image-registry/<servicio>:latest`.

Repositorios de imágenes en ECR referenciados por los manifiestos y `docker-compose.prod.yml`:
- `image-registry/client-gateway:latest`
- `image-registry/auth-ms:latest`
- `image-registry/products-ms:latest`
- `image-registry/orders-ms:latest`
- `image-registry/payments-ms:latest`

---

## 7. Despliegue en Kubernetes y AWS (EKS + Helm + ALB)

El directorio `k8s/tienda/` contiene el **Helm Chart** (`tienda-aws`, versión `0.1.0`) preparado para desplegar el ecosistema en AWS EKS.

### Estructura de `k8s/tienda/`

```text
k8s/tienda/
├── Chart.yaml                                  # Metadatos del chart (name: tienda-aws)
├── values.yaml                                 # Archivo de valores de Helm
├── iam_policy.json                             # Política IAM para AWS Load Balancer Controller
└── templates/
    ├── nats/
    │   ├── deployment.yml                      # Deployment del broker NATS
    │   └── service.yml                         # Service ClusterIP (:4222)
    ├── client-gateway/
    │   ├── deployment.yml                      # Deployment client-gateway (:3000)
    │   └── service.yml                         # Service NodePort (:3000)
    ├── payments-ms/
    │   ├── deployment.yml                      # Deployment payments-ms (:3000)
    │   └── service.yml                         # Service payments-webhook NodePort (:3000)
    ├── auth-ms/
    │   └── deployment.yml                      # Deployment auth-ms (solo NATS)
    ├── orders-ms/
    │   └── deployment.yml                      # Deployment orders-ms (solo NATS)
    ├── products-ms/
    │   └── deployment.yml                      # Deployment products-ms (solo NATS)
    └── ingress/
        └── ingress.yml                         # Ingress ALB (tienda-ingress)
```

### Configuración de Ingress y AWS Load Balancer Controller

El archivo `k8s/tienda/templates/ingress/ingress.yml` define el recurso `tienda-ingress` (`ingressClassName: alb`) con las siguientes anotaciones y reglas:
- `alb.ingress.kubernetes.io/scheme: internet-facing`
- `alb.ingress.kubernetes.io/target-type: ip`
- `alb.ingress.kubernetes.io/healthcheck-path: /`
- `alb.ingress.kubernetes.io/success-codes: "200-404"`
- **Reglas de tráfico HTTP**:
  - `/payments` (`Prefix`) -> `payments-webhook:3000`
  - `/` (`Prefix`) -> `client-gateway:3000`

> **Importante:** En `k8s/tienda/iam_policy.json` se incluye la política IAM necesaria para el **AWS Load Balancer Controller** (permisos para gestionar ALB/NLB, Target Groups, Security Groups, certificados ACM, WAF/Shield y Service-Linked Role). Asocie esta política al rol IAM de la ServiceAccount del controlador en su clúster EKS antes de aplicar el Ingress.

### Secretos Requeridos en el Clúster

Todos los Deployments (excepto `nats`) descargan sus imágenes privadas desde Amazon ECR usando `imagePullSecrets: [{ name: ecr-secret }]` y obtienen sus credenciales sensibles desde Secrets de Kubernetes. Cree los siguientes Secrets en el namespace destino antes de desplegar:

1. **Secreto de acceso a Amazon ECR (`ecr-secret`)**:
   ```bash
   kubectl create secret docker-registry ecr-secret \
     --docker-server=03526xxxxxx.dkr.ecr.us-east-2.amazonaws.com \
     --docker-username=AWS \
     --docker-password=$(aws ecr get-login-password --region us-east-2)
   ```

2. **Secreto de `auth-ms` (`auth-ms-secret`)**:
   ```bash
   kubectl create secret generic auth-ms-secret \
     --from-literal=DATABASE_URL="<MONGODB_CONNECTION_STRING>" \
     --from-literal=JWT_SECRET="<JWT_SECRET>"
   ```

3. **Secreto de `orders-ms` (`orders-ms-secret`)**:
   ```bash
   kubectl create secret generic orders-ms-secret \
     --from-literal=DATABASE_URL="<POSTGRESQL_CONNECTION_STRING>"
   ```

4. **Secreto de `payments-ms` (`payments-ms-secret`)**:
   ```bash
   kubectl create secret generic payments-ms-secret \
     --from-literal=STRIPE_SECRET="<STRIPE_SECRET>" \
     --from-literal=STRIPE_ENDPOINT_SECRET="<STRIPE_ENDPOINT_SECRET>"
   ```

> **Notas sobre configuración en Kubernetes:**
> - Todos los microservicios escuchan internamente en el puerto `3000` (`PORT: "3000"`) y se conectan a `NATS_SERVERS: "nats://nats"`.
> - En `k8s/tienda/templates/payments-ms/deployment.yml`, las variables `STRIPE_SUCCESS_URL` y `STRIPE_CANCEL_URL` apuntan actualmente a `http://localhost:3003/payments/success` y `http://localhost:3003/payments/cancel`; actualícelas con el DNS del ALB o su dominio público para redirecciones reales en producción.
> - `products-ms` utiliza SQLite en `file:/usr/src/app/data/dev.db` dentro del contenedor; si requiere persistencia entre reinicios de Pods en EKS, agregue un `PersistentVolumeClaim` montado en `/usr/src/app/data` o migre a una base externa.

### Instalación y Actualización con Helm

Para validar las plantillas generadas antes de aplicar:
```bash
helm template tienda-aws ./k8s/tienda
```

Para instalar o actualizar el despliegue en el clúster:
```bash
helm upgrade --install tienda-aws ./k8s/tienda
```

Verificar el estado de los Pods, Services y la dirección pública asignada al ALB por el Ingress:
```bash
kubectl get pods
kubectl get svc
kubectl get ingress tienda-ingress
```

Para desinstalar el release:
```bash
helm uninstall tienda-aws
```

---

## 8. Administración de Git Submodules

Cada microservicio reside en un repositorio independiente vinculado como submódulo en `.gitmodules`:

- `client-gateway` -> `https://github.com/Nest-Microservices-JE/client-gateway.git`
- `products-ms` -> `https://github.com/Nest-Microservices-JE/products-microservice.git`
- `orders-ms` -> `https://github.com/Nest-Microservices-JE/orders-microservice.git`
- `payments-ms` -> `https://github.com/Nest-Microservices-JE/payments-microservice.git`
- `auth-ms` -> `https://github.com/Nest-Microservices-JE/auth-microservice.git`

### Actualizar los submódulos a sus últimos commits remotos
```bash
git submodule update --remote
```

### Flujo de commits al modificar un microservicio
1. Confirme y suba los cambios dentro del directorio del submódulo primero:
   ```bash
   cd <nombre-submodulo>
   git add .
   git commit -m "Descripción del cambio"
   git push
   ```
2. Regrese a la raíz (`03-products-launcher`) y actualice la referencia del submódulo:
   ```bash
   cd ..
   git add <nombre-submodulo>
   git commit -m "Actualiza referencia de <nombre-submodulo>"
   git push
   ```

### Agregar un nuevo submódulo
```bash
git submodule add <url_del_repositorio> <nombre_carpeta>
git add .
git commit -m "Agrega nuevo submódulo"
git push
```
