### Pruebas de Perfilamiento

Se observó el funcionamiento de la aplicación en 3 dispositivos diferentes, con el fin de tener una visión amplia de la aplicación y del correcto funcionamiento de la misma.

Redmi Node 11 Android 10 Físico
Nexus 6 API 31 Android S Virtual
Xiaomi Poco X3 Android 12 Físico

Posteriormente se observaron los resultados y se compararon las gráficas proporcionadas por el Profiler

| HU     | Descripción                                                                                        | Observaciones                                                                                                                                                                                                      |
| ------ | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 01     | Se ingresa a la vista de Álbumes cargando la lista del RecycleView                                 | No se observa un aumento considerable en en uso de CPU o algún posible leak de memoria. Sin Embargo, se observa que el scroll de items en la lista no funciona de manera adecuada.                                 |
| 01-AD1 | Se ingresa a la vista de Álbumes cargando una lista de mas álbumes con imágenes de alta resolución | No se observa un aumento considerable en en uso de CPU o algún posible leak de memoria. Pero aumenta considerablemente el uso de Red en la aplicación y se observan picos de uso en los cambios de pestañas.       |
| 02     | Se ingresa al detalle de Álbumes cargando sus componentes. Ej. Lista de Canciones                  | No se observa un aumento considerable en en uso de CPU o algún posible leak de memoria. Se observa también cierto retraso al navegar por el ScrollView. En este caso se observa un aumento en el uso de RAM y RED. |
| 03     | Se ingresa a la vista de Artistas                                                                  | No se observa un aumento considerable en en uso de CPU o algún posible leak de memoria.                                                                                                                            |
| 05     | Se ingresa a la vista de listado de Coleccionistas                                                 | No se observa un aumento considerable en en uso de CPU o algún posible leak de memoria. Se observa un aumento en la actividad de CPU y Red al cambiar entre pestañas debido a la carga de datos.                   |
| 08     | Se ingresa evento para asociar track con álbum                                                     | No se observa un aumento considerable en en uso de CPU o algún posible leak de memoria.                                                                                                                            |