# Sistema de gestión de entregas de equipaje · Informe técnico de 2024

El sistema se desarrolló en Cancún, Quintana Roo, como Proyecto Terminal de Ingeniería en Datos e Inteligencia Organizacional para **Crew and Bag**, la empresa encargada de recoger equipaje recuperado en el aeropuerto y entregarlo en el destino del pasajero. La aplicación permite al personal registrar, consultar y dar seguimiento a las órdenes de entrega.

## 1. Problema y objetivos

Cuando un pasajero reportaba un equipaje extraviado, la aerolínea coordinaba la búsqueda. Una vez localizado, la aerolínea emitía una **Orden de Entrega de Equipaje** (BDO, por *Baggage Delivery Order*) y la enviaba a la empresa encargada de trasladarlo. Un operador recogía el equipaje y lo entregaba en el destino. Como parte de la operación manual, la persona que recibía el equipaje dejaba su nombre y firma, junto con la fecha y hora de entrega.

La empresa daba seguimiento a las órdenes mediante formularios impresos y hojas de Excel. Al acumularse los reportes, consultar un caso, conocer su estado o reunir datos para un resumen operativo requería revisar varios registros.

El objetivo fue centralizar la captura, consulta y actualización de las BDO, además de aprovechar los mismos registros para generar indicadores. El equipo también se propuso revisar el prototipo con el beneficiario e incorporar su retroalimentación durante el desarrollo.

## 2. Alcance de la aplicación

La aplicación empieza a intervenir cuando la empresa recibe una BDO. El personal captura la aerolínea, el número de referencia, el número de BDO, la zona y el destino. La API guarda la fecha de creación y vincula el reporte con el usuario que lo registró. Cada reporte inicia como **Pendiente** y su estado se puede actualizar conforme avanza la operación. El modelo contempla **Pendiente**, **Activo**, **Finalizado** y **Facturado**. La API registra la fecha de entrega cuando el reporte pasa a **Finalizado**.

| Área | Comportamiento observado en el código de referencia |
| --- | --- |
| Inicio de sesión | La API valida las credenciales y devuelve un token JWT para las solicitudes posteriores. |
| Reportes BDO | La pantalla permite registrar y consultar órdenes y actualizar su estado. La API lista todos los reportes para administradores y limita la consulta de los demás usuarios a su zona. |
| Usuarios | La ruta de la interfaz está disponible para administradores y supervisores. Las operaciones de administración tienen sus propias comprobaciones en la API. |
| Panel de indicadores | El administrador puede consultar recuentos por período, distribución por estado y tiempos promedio por zona. El recuento permite filtrar por aerolínea y estado. La interfaz permite descargar datos del panel en CSV. |

La búsqueda física del equipaje y el traslado siguen siendo actividades de la aerolínea y la empresa de entrega, respectivamente. La firma se recababa en el formulario de entrega. El modelo BDO de referencia guarda datos de la orden y del operador, sin un campo para la firma del receptor.

La implementación se puede consultar en las [rutas de Angular](https://github.com/cyrt-dev/PtFrontend/blob/6e6236753caf82ec58d51d3b041cbaaf7916a2af/src/app/app.routes.ts), [panel de indicadores](https://github.com/cyrt-dev/PtFrontend/blob/6e6236753caf82ec58d51d3b041cbaaf7916a2af/src/app/screens/dashboard/dashboard.component.ts), [modelo BDO](https://github.com/cyrt-dev/PtBackend/blob/f242febc622f873a17a7ef114035d63b5745a5e8/models/report.py) y [router de reportes](https://github.com/cyrt-dev/PtBackend/blob/f242febc622f873a17a7ef114035d63b5745a5e8/routers/reports.py).

## 3. Arquitectura y decisiones

La aplicación sigue una arquitectura cliente-servidor. Angular presenta la interfaz en el navegador y envía solicitudes HTTP a FastAPI. La API valida los datos y el acceso, aplica las reglas de los reportes y consulta o escribe documentos en MongoDB mediante PyMongo.

| Decisión | Cómo se refleja en la aplicación |
| --- | --- |
| Angular con TypeScript para la interfaz | Organiza la navegación, las pantallas, los formularios y los servicios que llaman a la API. |
| FastAPI en Python para el backend | Una aplicación reúne los módulos de usuarios, reportes e indicadores. Los modelos validan el formato de los datos que recibe la API. |
| MongoDB para el almacenamiento | Las órdenes BDO y las cuentas se guardan como documentos. Los indicadores se calculan a partir de los reportes almacenados. |
| JWT y roles para el acceso | La interfaz controla la navegación por rol. La API valida el token y aplica las comprobaciones de acceso que corresponden a cada operación. |

Los tres módulos se registran en una sola aplicación FastAPI. Véanse el [punto de entrada de FastAPI](https://github.com/cyrt-dev/PtBackend/blob/f242febc622f873a17a7ef114035d63b5745a5e8/main.py) y el [cliente de MongoDB](https://github.com/cyrt-dev/PtBackend/blob/f242febc622f873a17a7ef114035d63b5745a5e8/db/client.py).

## 4. Evolución del prototipo

El proyecto siguió un proceso iterativo de Desarrollo Rápido de Aplicaciones (RAD). El equipo levantó requisitos con el beneficiario y preparó un primer diseño con acceso, reportes, usuarios y un panel de indicadores. También elaboró un modelo conceptual para discutir qué datos requería la operación. Durante la implementación, las pantallas de reportes y usuarios se conectaron a la API y los indicadores pasaron a consultar datos almacenados.

El panel evolucionó con la retroalimentación del beneficiario. Incorporó recuentos por período, una distribución por estado y tiempos promedio de entrega por zona. Entre sus últimos ajustes se incluyeron filtros por aerolínea y estado y un cambio de color para distinguir los reportes finalizados.

## 5. Pruebas, resultados y limitaciones

Durante las demostraciones con Crew and Bag se generaron reportes y se revisaron los gráficos y filtros. Para comparar los tiempos de búsqueda, se registraron varias órdenes y después se localizaron por su identificador.

| Método de búsqueda | Tiempo aproximado |
| --- | --- |
| Consulta manual | 4 horas (240 minutos) |
| Consulta con la aplicación | 2 minutos |

A partir de estas cifras, la búsqueda tomó aproximadamente **3 horas y 58 minutos menos**, una **reducción estimada del 99.17 %**. El cálculo es `(240 - 2) / 240 × 100`. El resultado se limita al ejercicio de búsqueda por identificador durante las pruebas académicas. El desempeño en producción y el tiempo total de entrega quedan fuera de esa medición.

Durante la recuperación se hizo una comprobación independiente en PtBackend con Python 3.11 y MongoDB de pruebas. En la revisión [`579d479`](https://github.com/cyrt-dev/PtBackend/commit/579d47996c3c0e26075e5e4a951bfa73a056ef97), una cuenta ficticia inició sesión, creó una BDO y la recuperó desde la API. Se comprobó la persistencia del documento directamente en MongoDB. El alcance de esa prueba fue el flujo del backend con datos de prueba.

## 6. Referencias de la entrega

Las siguientes revisiones sirven como referencia histórica de la entrega académica de **noviembre de 2024**. Ambas se integraron el 22 de noviembre y eran las últimas revisiones de `main` en sus respectivos repositorios al 28 de noviembre de 2024. La revisión exacta utilizada en la presentación queda pendiente de confirmar.

| Repositorio | Revisión de referencia |
| --- | --- |
| PtFrontend | [`6e62367`](https://github.com/cyrt-dev/PtFrontend/commit/6e6236753caf82ec58d51d3b041cbaaf7916a2af) |
| PtBackend | [`f242feb`](https://github.com/cyrt-dev/PtBackend/commit/f242febc622f873a17a7ef114035d63b5745a5e8) |

Para consultar el arranque de las ramas actuales, véanse los README de [PtBackend](../README.md) y [PtFrontend](https://github.com/cyrt-dev/PtFrontend).
