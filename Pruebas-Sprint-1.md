De acuerdo a la estrategia de pruebas diseñada por el equipo, se deben realizar pruebas para las historias de usuario listar álbumes y listar artistas del presente sprint. Los resultados fueron los siguientes:


| Historia | Nombre                                              |Escenarios| Pruebas E2E | Issues | 
|---------------|------------------------------------------------|----------|-------------|--------|
| [HU01](HU01)  | Consultar catálogo de álbumes                  | 1. Se visualiza el listado de todos los álbumes con el año, el título y una pequeña descripción, así como también se muestra correctamente el encabezado correspondiente a Álbumes         |        OK   |     0  | 
| [HU03](HU03)  | Consultar el listado de artistas               | 1. Se visualiza el listado de todos los artistas, con su foto y su nombre, así como también se muestra correctamente el encabzado correspondiente a Artistas      |         OK  |      0 | 

Se realizaron pruebas manuales y automatizadas con Expresso, las cuales no arrojaron ningún error.
Dichas pruebas se realizaron usando el emulador integrado en Android Studio, en las versiones Lollipop y Marshmallow, así como en dispositivos físicos con la última versión disponible.
