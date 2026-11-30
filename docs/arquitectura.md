# Arquitectura del sistema de gestión de entregas de equipaje

La aplicación permite al personal de **Crew and Bag** registrar y consultar órdenes de entrega de equipaje (BDO). Angular presenta la interfaz en el navegador, FastAPI concentra la lógica de la API y MongoDB almacena los reportes y las cuentas del personal. El navegador se comunica con la API mediante HTTP. La API accede a MongoDB mediante PyMongo.

## Componentes y responsabilidades

| Componente | Responsabilidad | Punto de entrada |
| --- | --- | --- |
| PtFrontend · Angular | Navegación, formularios y presentación de reportes, usuarios e indicadores. La configuración registra el enrutador, `HttpClient` y el interceptor de autenticación. | [Arranque de Angular](https://github.com/cyrt-dev/PtFrontend/blob/84378385a5796b6eea8eae906f87cabd8ed3c191/src/main.ts) · [Configuración](https://github.com/cyrt-dev/PtFrontend/blob/84378385a5796b6eea8eae906f87cabd8ed3c191/src/app/app.config.ts) · [Rutas](https://github.com/cyrt-dev/PtFrontend/blob/84378385a5796b6eea8eae906f87cabd8ed3c191/src/app/app.routes.ts) |
| PtBackend · FastAPI | Expone los módulos de usuarios, reportes e indicadores bajo `/users`, `/reports` y `/dash`. Valida el acceso a las operaciones, aplica las reglas de consulta y convierte los documentos a respuestas JSON. | [Aplicación FastAPI](https://github.com/cyrt-dev/PtBackend/blob/d4bdf9eee35a6c1a45395743d6cdee68c7c48b62/main.py) · [Usuarios](https://github.com/cyrt-dev/PtBackend/blob/d4bdf9eee35a6c1a45395743d6cdee68c7c48b62/routers/users.py) · [Reportes](https://github.com/cyrt-dev/PtBackend/blob/d4bdf9eee35a6c1a45395743d6cdee68c7c48b62/routers/reports.py) · [Indicadores](https://github.com/cyrt-dev/PtBackend/blob/d4bdf9eee35a6c1a45395743d6cdee68c7c48b62/routers/dash.py) |
| MongoDB | Persiste las cuentas en `users` y los reportes en `reports`. El backend selecciona la base de datos mediante `MONGO_DB` y se conecta con una URI `mongodb+srv://`. | [Cliente de MongoDB](https://github.com/cyrt-dev/PtBackend/blob/d4bdf9eee35a6c1a45395743d6cdee68c7c48b62/db/client.py) |

## Consulta de reportes BDO

Al abrir la pantalla de reportes con una sesión activa, la aplicación solicita el listado permitido para la cuenta. La consulta devuelve una colección de reportes. Cada fila puede incluir el número de referencia, el número de BDO, el destino, la zona y el estado de entrega.

```mermaid
sequenceDiagram
    participant Vista as Pantalla de reportes
    participant Cliente as Servicios Angular
    participant API as FastAPI
    participant DB as MongoDB
    Vista->>Cliente: Solicitar reportes
    Cliente->>API: GET /reports/ con token
    API->>DB: Buscar cuenta por nombre
    DB-->>API: Cuenta con rol y zona
    API->>DB: Consultar reportes según rol y zona
    DB-->>API: Documentos de reportes
    API-->>Cliente: HTTP 200 con lista JSON
    Cliente-->>Vista: Actualizar filas de la tabla
```

1. **Interfaz.** `ReportsComponent.ngOnInit()` llama a `loadReports()`, que se suscribe a `ApiService.getReports()`. Ese servicio delega la petición a `ReportService.getReports()`. [Pantalla de reportes](https://github.com/cyrt-dev/PtFrontend/blob/84378385a5796b6eea8eae906f87cabd8ed3c191/src/app/screens/reports/reports.component.ts) · [ApiService](https://github.com/cyrt-dev/PtFrontend/blob/84378385a5796b6eea8eae906f87cabd8ed3c191/src/app/service/api.service.ts) · [ReportService](https://github.com/cyrt-dev/PtFrontend/blob/84378385a5796b6eea8eae906f87cabd8ed3c191/src/app/service/report.service.ts)
2. **Solicitud HTTP.** `ReportService` utiliza `environment.apiUrl` para formar `GET /reports/` y adjunta el encabezado `Authorization: Bearer …`. El interceptor registrado en Angular también establece el encabezado cuando encuentra un token en el navegador. [Configuración de entorno](https://github.com/cyrt-dev/PtFrontend/blob/84378385a5796b6eea8eae906f87cabd8ed3c191/src/environments/environment.ts) · [Interceptor](https://github.com/cyrt-dev/PtFrontend/blob/84378385a5796b6eea8eae906f87cabd8ed3c191/src/app/service/interceptors/auth_interceptor.ts)
3. **Identidad y acceso.** FastAPI valida el JWT, toma el nombre de usuario de `sub`, busca la cuenta en `users` y comprueba que esté activa. El router usa el rol de la cuenta recuperada para consultar `reports`. Para un administrador consulta todos los documentos. Para los demás roles aplica `delivery_zone = user.zone`. [Autenticación](https://github.com/cyrt-dev/PtBackend/blob/d4bdf9eee35a6c1a45395743d6cdee68c7c48b62/utils/auth.py) · [Búsqueda de usuarios](https://github.com/cyrt-dev/PtBackend/blob/d4bdf9eee35a6c1a45395743d6cdee68c7c48b62/utils/search.py) · [Consulta de reportes](https://github.com/cyrt-dev/PtBackend/blob/d4bdf9eee35a6c1a45395743d6cdee68c7c48b62/routers/reports.py)
4. **Respuesta.** `report_Schema()` convierte el identificador `_id` de MongoDB en un `id` de texto y selecciona los campos que devuelve la API. Angular transforma el JSON en filas para la tabla. [Conversión del reporte](https://github.com/cyrt-dev/PtBackend/blob/d4bdf9eee35a6c1a45395743d6cdee68c7c48b62/db/schema/report_schema.py) · [Pantalla de reportes](https://github.com/cyrt-dev/PtFrontend/blob/84378385a5796b6eea8eae906f87cabd8ed3c191/src/app/screens/reports/reports.component.ts)

## Configuración y alcance de la verificación

El frontend obtiene la dirección del backend de sus archivos de entorno. FastAPI admite solicitudes del frontend local desde `http://localhost:4200` y del origen de Render listado en `main.py`. La configuración de MongoDB y la clave para firmar los tokens se leen en el backend. El README de cada repositorio contiene sus pasos de arranque. [README de este repositorio](../README.md)

El recorrido se contrastó con el código de ambos repositorios. La verificación independiente del backend en la fase de recuperación comprobó que una cuenta ficticia podía iniciar sesión, crear y consultar una BDO y que el documento persistía en una instancia real de MongoDB de pruebas. Esa verificación se hizo a nivel de API. [Informe técnico de 2024](informe-tecnico.md)
