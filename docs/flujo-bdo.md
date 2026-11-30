# Flujo de una BDO y permisos por rol

Una Orden de Entrega de Equipaje (BDO, por *Baggage Delivery Order*) identifica el encargo que recibe **Crew and Bag** para trasladar equipaje recuperado. La aplicación registra la orden, permite consultarla y guarda el estado que el personal asigna conforme avanza el trabajo.

## Registro y consulta

1. En la pantalla de reportes, el personal selecciona **Nuevo BDO** y captura el número de referencia, el número de BDO, la aerolínea, el destino y la zona de entrega. La interfaz comprueba que esos campos se hayan completado antes de enviar el formulario. [Formulario](https://github.com/cyrt-dev/PtFrontend/blob/dca62153cca7f9b2d28e133b4ce8bb3fe12f86b1/src/app/screens/reports/reports.component.html) · [Validación en Angular](https://github.com/cyrt-dev/PtFrontend/blob/dca62153cca7f9b2d28e133b4ce8bb3fe12f86b1/src/app/screens/reports/reports.component.ts)
2. FastAPI registra la fecha de creación, vincula la orden con la cuenta que la capturó y fija el estado inicial en **Pendiente**. El reporte queda guardado en MongoDB. [Modelo de orden](https://github.com/cyrt-dev/PtBackend/blob/3fb5035086f4ea8336be02a1a8fab11db03f9ba4/models/report.py) · [Router de reportes](https://github.com/cyrt-dev/PtBackend/blob/3fb5035086f4ea8336be02a1a8fab11db03f9ba4/routers/reports.py)
3. La pantalla muestra los reportes que devuelve la API. Para administradores, el listado abarca todas las zonas. Para operadores y supervisores, la API filtra por la zona de la cuenta. El personal puede abrir el diálogo de estado desde una fila del listado. [Tabla de reportes](https://github.com/cyrt-dev/PtFrontend/blob/dca62153cca7f9b2d28e133b4ce8bb3fe12f86b1/src/app/shared/table/table.component.html) · [Router de reportes](https://github.com/cyrt-dev/PtBackend/blob/3fb5035086f4ea8336be02a1a8fab11db03f9ba4/routers/reports.py)

### Ejemplo ficticio

Un operador de la zona **Cancún** registra la BDO **41002**, referencia **41001**, para **Aerolínea de ejemplo** con destino en **Grand Oasis**. La BDO queda **Pendiente**. Cuando comienza el traslado, el personal la marca **Activa**. Al concluir la entrega, selecciona **Finalizado** y la API guarda la fecha de entrega. Después puede marcarla **Facturado**.

## Estados y transiciones

| Estado actual | Siguiente estado permitido |
| --- | --- |
| Pendiente | Activo |
| Activo | Finalizado o Facturado |
| Finalizado | Facturado |
| Facturado | Sin transición posterior |

El diálogo muestra **Activo**, **Finalizado** y **Facturado**. FastAPI decide cuáles acepta a partir del estado guardado. Repetir el estado, regresar a uno anterior o pasar directamente de **Pendiente** a **Finalizado** o **Facturado** produce HTTP 400 por la regla de transición. La fecha de entrega se asigna al pasar a **Finalizado**. Una orden que pasa de **Activo** a **Facturado** puede quedar sin fecha de entrega. [Opciones de la interfaz](https://github.com/cyrt-dev/PtFrontend/blob/dca62153cca7f9b2d28e133b4ce8bb3fe12f86b1/src/app/shared/table/table.component.html) · [Reglas y persistencia](https://github.com/cyrt-dev/PtBackend/blob/3fb5035086f4ea8336be02a1a8fab11db03f9ba4/routers/reports.py)

## Permisos por rol

| Acción | Operador | Supervisor | Administrador | Dónde se aplica |
| --- | --- | --- | --- | --- |
| Abrir reportes y registrar una BDO | Sí | Sí | Sí | Angular habilita la pantalla para sesiones activas. FastAPI requiere una cuenta autenticada y activa para registrar. |
| Consultar el listado de BDO | Su zona | Su zona | Todas las zonas | FastAPI filtra la consulta según el rol y la zona. |
| Cambiar el estado desde una fila visible | Sí | Sí | Sí | Angular muestra el control en la tabla. FastAPI comprueba la sesión y la transición. |
| Abrir el panel de indicadores | — | — | Sí | Angular restringe la ruta y FastAPI exige el rol administrador para consultar indicadores. |
| Abrir la pantalla de usuarios | — | Sí | Sí | Angular restringe la navegación a supervisor y administrador. |

Los permisos de navegación y las reglas de cada operación se comprueban en sus capas correspondientes. El alcance por zona de esta matriz corresponde al listado de reportes. [Rutas de Angular](https://github.com/cyrt-dev/PtFrontend/blob/dca62153cca7f9b2d28e133b4ce8bb3fe12f86b1/src/app/app.routes.ts) · [Guard de administración](https://github.com/cyrt-dev/PtFrontend/blob/dca62153cca7f9b2d28e133b4ce8bb3fe12f86b1/src/app/auth/admin.guard.ts) · [Guard de supervisión](https://github.com/cyrt-dev/PtFrontend/blob/dca62153cca7f9b2d28e133b4ce8bb3fe12f86b1/src/app/auth/supervisor.guard.ts) · [Router de reportes](https://github.com/cyrt-dev/PtBackend/blob/3fb5035086f4ea8336be02a1a8fab11db03f9ba4/routers/reports.py) · [Router de indicadores](https://github.com/cyrt-dev/PtBackend/blob/3fb5035086f4ea8336be02a1a8fab11db03f9ba4/routers/dash.py)

## Verificación

El frontend se revisó a partir de sus rutas, controles y plantillas. En el backend se usaron tres cuentas ficticias y dos BDO en zonas distintas con una instancia local real de MongoDB. La prueba confirmó la creación y persistencia de reportes, el alcance del listado para los tres roles, el acceso al indicador de estados y las transiciones descritas, incluida la asignación de la fecha de entrega. La base temporal se retiró al concluir.

[Guía de arquitectura](arquitectura.md) · [Informe técnico de la entrega académica](informe-tecnico.md)
