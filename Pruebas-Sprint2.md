De acuerdo a la estrategia de pruebas diseñada por el equipo, se deben realizar pruebas para las historias de usuario listar álbumes y listar artistas del presente sprint. Los resultados fueron los siguientes:


| Historia | Nombre                                              |Escenarios| Pruebas E2E | Issues | 
|---------------|------------------------------------------------|----------|-------------|--------|
| [HU02](HU02)  | Consultar la información detallada de un álbum               | 1. Se visualiza el listado de todos los álbumes con el año, el título y una pequeña descripción, así como también se muestra correctamente el encabezado correspondiente a Álbumes         |           |       | 
| [HU05](HU05)  | Consultar listado de coleccionistas             | 1. Se visualiza el listado de todos los artistas, con su foto y su nombre, así como también se muestra correctamente el encabezado correspondiente a Artistas      |           |       | 
| [HU07](HU07)  | Crear un álbum              | 1 Se pueden agregar un álbum nuevo al listado.    |           |       | 

Se realizaron pruebas manuales y automatizadas con Expresso, las cuales no arrojaron ningún error.
Dichas pruebas se realizaron usando el emulador integrado en Android Studio, en las versiones Lollipop y Marshmallow, así como en dispositivos físicos con la última versión disponible.