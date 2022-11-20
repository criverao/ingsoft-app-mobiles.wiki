De acuerdo a la estrategia de pruebas diseñada por el equipo, se deben realizar pruebas para las historias de usuario consultar la información detallada de un álbum,  consultar listado de coleccionistas y crear álbum del presente sprint. Los resultados fueron los siguientes:


| Historia | Nombre                                              |Escenarios| Pruebas E2E | Issues | 
|---------------|------------------------------------------------|----------|-------------|--------|
| [HU02](HU02)  | Consultar la información detallada de un álbum               | 1. Se visualiza el listado de todos los álbumes con foto,  año, título y descripción        |           |       | 
|               |              | 2. Se muestra correctamente el encabezado de álbum        |           |       | 
|               |              | 3. Se puede dar click a un álbum y acceder a los detalles     |           |       | 
|               |              | 4. Se puede ver correctamente el encabezado detalle de álbum      |           |       | 
|               |              | 5. Se puede ver los detalles de álbum con sus canciones, comentarios y acerca del álbum    |           | 
|               |              | 6. Se puede navegar desde esta ventana a otras opciones de menú de la aplicación |           |       | 
| [HU05](HU05)  | Consultar listado de coleccionistas             | 1. Se visualiza el listado de todos los coleccionistas, con su foto,  nombre e email.     |           |       | 
|               |                                                 | 2. Se muestra correctamente el encabezado correspondiente a Coleccionistas      
|               |              | 3. Se puede navegar desde esta ventana a otras opciones de menú de la aplicación |           |       | 
| [HU07](HU07)  | Crear un álbum              | 1. Existen validaciones para los campos solicitados.    |           |       | 
|               |                             | 2. Se muestra correctamente el encabezado de álbum   |           |       | 
|               |                             | 3. Se muestra un botón de cancelar para abandonar el proceso  |           |       | 
|               |                             | 4. Se muestra un botón de crear para añadir un nuevo álbum   |           |       | 
|               |                             | 5. Se visualiza el nuevo álbum creado en el listado   |           |       | 

Se realizaron pruebas manuales y automatizadas con Expresso, las cuales no arrojaron ningún error.
Dichas pruebas se realizaron usando el emulador integrado en Android Studio, en las versiones Lollipop y Marshmallow, así como en dispositivos físicos con la última versión disponible.