De acuerdo a la estrategia de pruebas diseñada por el equipo, se deben realizar pruebas para las historias de usuario Consultar la información detallada de un artista , Consultar la información detallada de coleccionista Y Asociar tracks con un álbum del presente sprint. Los resultados fueron los siguientes:


| Historia | Nombre                                              |Escenarios| Pruebas E2E | Issues | 
|---------------|------------------------------------------------|----------|-------------|--------|
| [HU04](HU04)  | Consultar la información detallada de un artista              | 1. Se visualiza el listado de todos los artistas con nombre y tipo       |      OK     |    0   | 
|               |              | 2. Se puede dar click a un artista y acceder a los detalles      |      OK     |    0   | 
|               |              | 3. Se muestra correctamente el encabezado detalle de artista   |     OK      |    0   | 
|               |              | 4. Se puede ver correctamente la foto, nombre, fecha de creación y tipo de artista     |     OK      |   0    | 
|               |              | 5. Se puede ver los detalles de álbum con sus canciones, comentarios y acerca del álbum    |     OK      | 0
|               |              | 6. Se puede ver los lanzamientos realizados por el artista con foto, año, nombre y descripción | OK | 0 | 
|               |              | 7. Se puede ver el titulo de la sección "Acerca de la banda" con la descripción|      OK     |    0   | 
|               |              | 8. Se puede ver el titulo de la sección "Premios" con el año y la descripción|      OK     |    0   | 
|               |              | 9. Se puede navegar desde esta ventana a otras opciones de menú de la aplicación |      OK     |    0   | 
| [HU06](HU06)  | Consultar la información detallada de coleccionista           | 1. Se visualiza el listado de todos los coleccionistas con  email y teléfono    |      OK     |    0   | 
|               |              | 2. Se puede dar click a un coleccionista y acceder a los detalles      |      OK     |    0   | 
|               |        | 3. Se muestra correctamente el encabezado detalle de coleccionista   |      OK       |        0    |   
|               |        | 4. Se puede ver un listado de los álbumes del coleccionista con foto, nombre, genero, precio y estado | OK |        0 |   
|               |        | 5. Se puede ver un listado de los artistas favoritos del coleccionista con foto, nombre y descripción  | OK |        0 |  
|             |          | 6. Se puede navegar desde esta ventana a otras opciones de menú de la aplicación |    OK       |    0   | 
| [HU08](HU08)  | Asociar tracks con un álbum           | 1. Se muestra correctamente el encabezado detalles de álbum     |     OK      |    0   | 
|               |                             | 2. Se puede registrar una canción añadiendo nombre y duración   |     OK      |    0   | 
|               |                             | 2. Se muestra un botón de cancelar para abandonar el proceso   |     OK      |    0   | 
|               |                             | 3. Se muestra un botón de crear para añadir una nueva canción |     OK      |    0   | 
|               |                             | 4. Se visualiza la nueva canción creada  |      OK     |    0   | 

Se realizaron pruebas manuales y automatizadas con Expresso, las cuales no arrojaron ningún error.
Dichas pruebas se realizaron usando el emulador integrado en Android Studio, en las versiones Lollipop y Marshmallow, así como en dispositivos físicos con la última versión disponible.