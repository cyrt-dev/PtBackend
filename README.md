# Sistema de gestión de entregas de equipaje · Backend

Este sistema se desarrolló como Proyecto Terminal de Ingeniería en Datos e Inteligencia Organizacional para **Crew and Bag**, una empresa que recolecta equipaje recuperado en el aeropuerto y lo entrega en el destino del pasajero. La operación se organiza a partir de las Órdenes de Entrega de Equipaje (BDO, por *Baggage Delivery Order*) emitidas por las aerolíneas.

El equipo de la empresa utilizaba formularios impresos y hojas de Excel para dar seguimiento a las órdenes. Con el aumento del volumen de reportes, consultar casos anteriores y reunir información para revisar la operación exigía buscar en varios registros. El proyecto buscó centralizar los datos de cada orden para que el personal pudiera consultarlos durante la entrega y utilizarlos después para revisar los resultados de la operación.

Este repositorio contiene la API en FastAPI que consume [PtFrontend](https://github.com/cyrt-dev/PtFrontend). La API gestiona el inicio de sesión, aplica permisos según el rol y utiliza MongoDB para almacenar las órdenes y las cuentas del personal.

El [informe técnico de la entrega académica de 2024](docs/informe-tecnico.md) describe el proceso original, el alcance de la aplicación y la evidencia de las pruebas.

La [guía de arquitectura](docs/arquitectura.md) explica cómo se conectan Angular, FastAPI y MongoDB y describe el recorrido de una consulta de BDO.

La [guía del flujo de BDO](docs/flujo-bdo.md) describe el registro de una orden, sus cambios de estado y las acciones disponibles por rol.

El [registro de decisiones técnicas](docs/decisiones-tecnicas.md) explica las elecciones del equipo y cómo evolucionó el prototipo.

La [guía de la API y el modelo de datos](docs/api-y-datos.md) reúne las rutas, los permisos y ejemplos de cómo se registran las cuentas y las BDO.

## Entrega académica de 2024

Las ramas `academica/v0` conservan el código de la entrega del Proyecto Terminal de noviembre de 2024. Para consultar ambos componentes de esa versión, abre las ramas históricas de [PtFrontend](https://github.com/cyrt-dev/PtFrontend/tree/academica/v0) y [PtBackend](https://github.com/cyrt-dev/PtBackend/tree/academica/v0).

## Órdenes de entrega e indicadores

Cada orden registra datos como la aerolínea, el número de BDO, la referencia, la zona de entrega y el destino. El personal puede actualizar el estado de la orden a medida que avanza su gestión. El sistema contempla cuatro estados: **Pendiente**, **Activo**, **Finalizado** y **Facturado**.

La API utiliza esos mismos registros para calcular los indicadores que se muestran en el panel de administración, como la distribución de los reportes por estado y el tiempo promedio de finalización por zona.

| Ruta base | Responsabilidad |
| --- | --- |
| `/users` | Inicio de sesión, consulta de la cuenta actual y gestión de usuarios según el rol. |
| `/reports` | Registro y consulta de órdenes BDO y actualización del estado de entrega. |
| `/dash` | Recuentos de reportes, porcentajes por estado y tiempos promedio de finalización. |

## Desarrollo local

Se requiere Python 3.11 y acceso a una instancia de MongoDB compatible con conexiones `mongodb+srv`. Ejecuta los comandos desde la raíz del repositorio.

### 1. Instalar las dependencias

Para Windows con PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Para macOS o Linux:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

### 2. Configurar la API

Crea un archivo `.env` en la raíz del repositorio con las siguientes variables.

| Variable | Descripción |
| --- | --- |
| `MONGO_USER` | Usuario de MongoDB. |
| `MONGO_PASSWORD` | Contraseña del usuario de MongoDB. |
| `MONGO_HOST` | Host de MongoDB, sin el prefijo `mongodb+srv://`. |
| `MONGO_DB` | Nombre de la base de datos. |
| `SECRET_KEY` | Clave que utiliza la API para firmar y verificar los tokens. |
| `ALGORITHM` | Algoritmo de firma JWT, por ejemplo `HS256`. |
| `ACCESS_TOKEN_DURATION` | Duración del token de acceso en minutos, expresada como un número entero. |

### 3. Iniciar la API

Para Windows con PowerShell:

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

Para macOS o Linux:

```bash
.venv/bin/python -m uvicorn main:app --reload
```

Abre `http://localhost:8000/docs` para comprobar que la API arrancó y consultar sus rutas. Para verificar el inicio de sesión y las operaciones con datos, utiliza una cuenta existente en la base configurada.

La API admite solicitudes desde `http://localhost:4200`, el origen predeterminado del servidor de desarrollo del frontend.
