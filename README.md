### ⚠️ Este proyecto migró al repositorio unificado: https://github.com/norkadev/microservicios

---
### 📦 Inventory Service

Microservicio encargado de la gestión de stock y reservas de inventario (`InventoryItem` / `StockReservation`), diseñado bajo principios de **alta resiliencia, consistencia eventual y tolerancia a fallos** utilizando **Spring Boot** y **RabbitMQ**.

---

## 🏗️ Arquitectura y Patrones Implementados

Este servicio implementa patrones clave para sistemas distribuidos orientados a eventos:

* **Reserva Atómica y Control de Concurrencia:** Garantiza que múltiples órdenes concurrentes sobre un mismo `SKU` nunca generen saldos negativos ni sobreventa.
  * Ejecuta actualizaciones atómicas condicionales en base de datos (`available_quantity >= quantity`) combinadas con bloqueo optimista (`@Version`) para operaciones administrativas de reabastecimiento.
* **Consumidor Idempotente (`Idempotent Consumer`):** Protege el estado del inventario frente a entregas duplicadas (*at-least-once*) desde el broker.
  * Registra cada `eventId` en la tabla `processed_events` dentro de la misma transacción de negocio y mantiene una restricción única por `order_id` en `stock_reservations`.
* **Transactional Outbox Pattern:** Asegura la atomicidad entre la reserva de stock en la base de datos y la publicación de eventos de respuesta (`StockReserved`, `StockRejected`) hacia **RabbitMQ**, evitando pérdida de mensajes ante caídas del broker.
* **Dead Letter Queue (DLQ) y Reintentos con Backoff:** Reintenta fallos transitorios de forma exponencial y enruta mensajes malformados o con claves de enrutamiento desconocidas hacia `inventory-service.order-queue.dlq`.
* **Paginación Estandarizada:** Implementa `Pageable` con serialización limpia (`PageSerializationMode.VIA_DTO`) y límite máximo de tamaño de página (`max-page-size=100`).

---

## 🛠️ Stack Tecnológico

* **Java 21** / **Spring Boot 4.1.x**
* **Spring Data JPA** (Persistencia, consultas atómicas y control transaccional)
* **RabbitMQ** (Mensajería asíncrona basada en eventos)
* **Base de Datos Relacional** (H2 en memoria)
* **SpringDoc OpenAPI (Swagger UI)** (Documentación interactiva de la API)

---

## 🚀 Endpoints Principales

| Método | Ruta | Descripción | Cabeceras requeridas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/inventory` | Lista el inventario de forma paginada (`page`, `size`, `sort`). | Ninguna |
| `GET` | `/api/inventory/{sku}` | Consulta el stock disponible y reservado de un `SKU`. | Ninguna |
| `POST` | `/api/inventory/{sku}/restock` | Reabastece unidades de un `SKU` existente o crea uno nuevo. | `Content-Type: application/json` |

### Ejemplo de Reabastecimiento (`POST /api/inventory/{sku}/restock`)

**Headers:**
```http
Content-Type: application/json
```

**Request Body:**
```json
{
  "quantity": 25
}
```

**Response (`200 OK`):**
```json
{
  "id": "11111111-1111-1111-1111-111111111001",
  "sku": "SKU-1001",
  "availableQuantity": 35,
  "reservedQuantity": 0,
  "createdAt": "2026-11-23T15:00:00Z",
  "updatedAt": "2026-11-23T15:30:00Z"
}
```

---

## 📡 Eventos (RabbitMQ)

### Eventos Consumidos (`orders.exchange` → `inventory-service.order-queue`)

* **`OrderCreated`**: Intenta reservar el stock solicitado. Si tiene éxito emite `StockReserved`; si el SKU no existe o no hay unidades suficientes emite `StockRejected`.
* **`OrderCancelled`**: Libera una reserva activa asociada al `orderId` devolviendo las unidades al stock disponible.

### Eventos Publicados (`inventory.exchange` vía Outbox)

* **`StockReserved`**: Emitido cuando el stock fue reservado exitosamente para la orden.
* **`StockRejected`**: Emitido cuando la reserva falla por `UNKNOWN_SKU` o `INSUFFICIENT_STOCK`.

---

## 📖 Documentación de la API y Consola H2

Una vez iniciada la aplicación, puedes explorar la API y verificar el estado de las tablas desde:

* **Swagger UI:**
  ```text
  http://localhost:8082/swagger-ui.html
  ```
* **Consola H2:**
  ```text
  http://localhost:8082/h2-console
  ```
  *(JDBC URL: `jdbc:h2:mem:inventory`, User: `sa`, Password: vacío)*
