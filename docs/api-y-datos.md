# API y modelo de datos

La API de PtBackend recibe las solicitudes del frontend, aplica las reglas de acceso y guarda en MongoDB las cuentas del personal y las órdenes de entrega de equipaje (BDO). En desarrollo local, `/docs` abre la interfaz de OpenAPI y `/openapi.json` expone el esquema. Los routers completan ese contrato con las reglas por rol, zona y estado. [Aplicación FastAPI](../main.py) · [Guía de arquitectura](arquitectura.md)

## Autenticación

`POST /users/login` recibe `username` y `password` como formulario URL codificado. Devuelve un JWT en `token`, junto con `token_type` y `role`. Para las operaciones protegidas, envía el encabezado `Authorization: Bearer <token>`. La API valida el token y consulta la cuenta para determinar su rol, su zona y si sigue activa. [Inicio de sesión](../routers/users.py) · [Dependencia de autenticación](../utils/auth.py)

## Operaciones

### Cuentas

| Método y ruta | Entrada | Acceso | Resultado |
| --- | --- | --- | --- |
| `POST /users/login` | Formulario con `username` y `password` | Público | `200` con el token y el rol. |
| `GET /users/me` | Token | Cuenta activa | `200` con la cuenta de la sesión. |
| `GET /users/all` | Token | Cuenta activa | `200` con la lista de cuentas. |
| `POST /users/` | JSON con nombres, rol, zona y contraseña | Admin o Supervisor | `201` con la cuenta creada. |
| `PUT /users/change-role/` | Parámetros de consulta `user_id` y `new_role` | Admin | `200` con la cuenta actualizada. |
| `PUT /users/change-password/{user_id}` | ID en la ruta y campo de formulario `password_request` | Admin. Supervisor, para cuentas de Operador. | `200` con un mensaje de confirmación. |

Los roles contemplados por la aplicación son `Admin`, `Supervisor` y `Operador`. Los permisos de la tabla corresponden al router de FastAPI. Para consultar qué pantallas puede abrir cada rol en Angular, revisa la guía del flujo. [Router de usuarios](../routers/users.py) · [Acciones por rol](flujo-bdo.md)

### Órdenes BDO

| Método y ruta | Entrada | Acceso | Resultado |
| --- | --- | --- | --- |
| `GET /reports/` | Token | Cuenta activa. Admin consulta todas las zonas. Supervisor y Operador consultan su zona. | `200` con la lista de órdenes visibles. |
| `POST /reports/` | JSON con los cinco campos de captura | Cuenta activa | `201` con la orden en estado `Pendiente`. |
| `PUT /reports/` | Parámetros de consulta `report_id` y `delivery_status` | Cuenta activa | `200` con la orden después del cambio. La API valida la transición. |

La orden puede avanzar de `Pendiente` a `Activo`, de `Activo` a `Finalizado` o `Facturado`, y de `Finalizado` a `Facturado`. Las transiciones inválidas devuelven `400`. El router registra la fecha de entrega al pasar a `Finalizado`. [Router de reportes](../routers/reports.py) · [Flujo de BDO](flujo-bdo.md)

### Indicadores

Las tres rutas requieren una cuenta activa con rol `Admin`. Se calculan a partir de la colección de reportes. [Router de indicadores](../routers/dash.py) · [Modelos de respuesta](../models/dash.py)

| Método y ruta | Parámetros de consulta | Resultado |
| --- | --- | --- |
| `GET /dash/` | `filter` obligatorio. `month`, `year`, `operator_id`, `airline` y `delivery_status` opcionales. | `reports` contiene los recuentos por periodo. `reports_data` incluye el detalle para `15 days` y `monthly`. |
| `GET /dash/average-completion-times` | `delivery_zone` obligatorio. | `completion_times` contiene el tiempo promedio en horas, del registro a la entrega, agrupado por zona y destino. |
| `GET /dash/status-percentages` | `operator_id` opcional. | `statuses` contiene los porcentajes por estado. El cálculo trunca el porcentaje a un entero antes de devolverlo. |

`filter` acepta `15 days`, `monthly`, `year` y `all years`. Los dos primeros agrupan por día, `year` agrupa por mes y `all years` por año. El recuento incluye `Finalizado` y `Facturado` si se omite `delivery_status`. Para los periodos con corte de fechas, indicar explícitamente uno de esos estados usa la fecha de entrega. Los demás casos usan la fecha de creación. [Consulta del tablero](../routers/dash.py)

## Campos de entrada, persistencia y respuesta

MongoDB genera un `_id` de tipo `ObjectId` para cada documento. La API lo devuelve como `id` de texto. Los indicadores se calculan a partir de `reports` al consultar el tablero. [Cliente de MongoDB](../db/client.py) · [Conversión de cuentas](../db/schema/user_schema.py) · [Conversión de reportes](../db/schema/report_schema.py)

| Colección | El cliente envía en el alta | El backend agrega al guardar | La API devuelve |
| --- | --- | --- | --- |
| `users` | `first_name`, `last_name`, `role`, `zone` y `password`. | `username` generado a partir de las iniciales, `full_name` y `disabled: false`. El valor guardado en `password` es un hash bcrypt. | `id`, `username`, `full_name`, nombres, `role`, `zone` y `disabled`. Las respuestas de cuenta omiten `password`. |
| `reports` | `airline`, `reference_number`, `bdo_number`, `delivery_zone` y `destination`. Los números de referencia y BDO son enteros. | `creation_date`, `operator` con el ID y nombre de la cuenta autenticada, y `delivery_status: Pendiente`. `delivery_date` se guarda al marcar la orden como `Finalizado`. | `id`, los cinco campos de captura, fechas, operador y estado. `delivery_date` se devuelve como `null` mientras falte en el documento. |

OpenAPI muestra campos opcionales como `username` en el alta de usuarios y `delivery_status` en el alta de reportes porque los modelos se reutilizan. Los handlers de creación generan esos valores. Las fechas de las BDO se serializan en ISO 8601 sin sufijo de zona horaria. [Modelo de cuenta](../models/user.py) · [Modelo de orden](../models/report.py)

## Ejemplos con datos ficticios

### Inicio de sesión

Ejemplo de formulario para `POST /users/login`. `TOKEN_DE_EJEMPLO` representa el valor que devuelve la API.

```text
Content-Type: application/x-www-form-urlencoded

username=AM&password=ClaveDePrueba-42
```

Respuesta `200`.

```json
{
  "token": "TOKEN_DE_EJEMPLO",
  "token_type": "bearer",
  "role": "Operador"
}
```

### Alta de cuenta

Cuerpo JSON para `POST /users/`, con una sesión de administrador o supervisor.

```json
{
  "first_name": "Ana",
  "last_name": "Mora",
  "role": "Operador",
  "zone": "Zona de ejemplo",
  "password": "ClaveDePrueba-42"
}
```

Respuesta `201` en una base de prueba donde las iniciales `AM` están disponibles.

```json
{
  "id": "000000000000000000000101",
  "username": "AM",
  "full_name": "Ana Mora",
  "first_name": "Ana",
  "last_name": "Mora",
  "role": "Operador",
  "zone": "Zona de ejemplo",
  "disabled": false
}
```

### Registro de una BDO

Cuerpo JSON para `POST /reports/`, con el token de la cuenta de Ana.

```json
{
  "airline": "Aerolínea de ejemplo",
  "reference_number": 41001,
  "bdo_number": 41002,
  "delivery_zone": "Zona de ejemplo",
  "destination": "Hotel de ejemplo"
}
```

Respuesta `201`.

```json
{
  "id": "000000000000000000000201",
  "creation_date": "2024-11-20T10:30:00",
  "delivery_date": null,
  "airline": "Aerolínea de ejemplo",
  "reference_number": 41001,
  "bdo_number": 41002,
  "delivery_zone": "Zona de ejemplo",
  "destination": "Hotel de ejemplo",
  "operator": {
    "operator_id": "000000000000000000000101",
    "operator_name": "Ana Mora"
  },
  "delivery_status": "Pendiente"
}
```

Para iniciar la entrega, envía `PUT /reports/?report_id=000000000000000000000201&delivery_status=Activo`. La respuesta `200` conserva el formato de la orden creada y devuelve `delivery_status` como `Activo`. Usa el ID que devuelve el alta al probar el flujo en local.

### Distribución de estados

Si la orden del ejemplo es la única asociada a esa cuenta, `GET /dash/status-percentages?operator_id=000000000000000000000101` devuelve la siguiente respuesta `200` para una sesión de administrador.

```json
{
  "statuses": [
    {
      "status": "Activo",
      "percentage": 100.0
    }
  ]
}
```
