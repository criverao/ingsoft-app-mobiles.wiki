### Pruebas de Perfilamiento

Se observó el funcionamiento de la aplicación en 3 dispositivos diferentes, con el fin de tener una visión amplia de la aplicación y del correcto funcionamiento de la misma.

1. Redmi Node 11 Android 10 Físico
2. Nexus 6 API 31 Android S Virtual
3. Xiaomi Poco X3 Android 12 Físico

Posteriormente se observaron los resultados y se compararon las gráficas proporcionadas por el Profiler

| HU     | Descripción                                                                                        | Observaciones                                                                                                                                                                                                      |
| ------ | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 01     | Se ingresa a la vista de Álbumes cargando la lista del RecycleView                                 | No se observa un aumento considerable en en uso de CPU o algún posible pico de memoria.                                 |
| 01-AD1 | Se ingresa a la vista de Álbumes cargando una lista de mas álbumes con imágenes de media-alta resolución | No se observa un aumento considerable en en uso de CPU o algún posible pico de memoria. Pero aumenta considerablemente el uso de Red en la aplicación y se observan picos de uso en los cambios de pestañas debido al peso de los archivos.       |
| 02     | Se ingresa a la función de creación de Álbumes cargando sus componentes de interfaz. Ej. Campos de texto y selectores para fechas | No se observa un aumento considerable en en uso de CPU o algún posible pico de memoria. Se observa un aumento en el uso de RAM y RED. |
| 03     | Se ingresa a la vista de Artistas                                                                  | No se observa un aumento considerable en en uso de CPU o algún posible pico de memoria.                                                                                                                            |
| 05     | Se ingresa a la vista de listado de Coleccionistas                                                 | No se observa un aumento considerable en en uso de CPU o algún posible leak de memoria. Se observa un aumento en la actividad de CPU y Red al cambiar entre pestañas debido a la carga de datos.                   |

#### Nota:
Se observa una relación en el aumento de uso de Energía en el dispositivo proporcional al número de peticiones web ejecutadas en los eventos. También es necesario tener en cuenta los recursos de hardware de cada dispositivo

### Conclusiones e Issues
La aplicación se ve afectada en aspectos como la Memoria y Red cuando las listas de items tienden a ser grandes en cualquiera de las vistas, o cuando las imágenes son de alta resolución. Por tal motivo, se proponen las siguientes acciones de mejora, con el fin de tener un mejor comportamiento en la siguiente entrega:

* Reducir la cantidad de peticiones aplicando una táctica de caching que se realizan sobre todo entre cambios de pestañas, con el fin de no hacer una nueva petición al servidor cada que se pase por una pestaña específica.
* Optimizar el uso de imágenes en las listas en tamaño, teniendo una en baja resolución para la miniatura y otra de alta resolución para la vista detallada de cada ítem.
* Aplicar corrutinas en las listas donde se prevee tener una gran cantidad de Items como Coleccionistas y Álbumes.

Aquí se anexan algunas de las gráficas obtenidas en el proceso de perfilamiento realizado después de realizar las respectivas micro-optimizaciones:

### CPU: 
Aquí se pueden observar los picos de procesador relacionados a dos puntos importantes de la aplicación: el primero, cuando se hizo clic en la lista de álbumes, y el segundo, cuando se hizo clic en la lista de coleccionistas

![CPU](https://user-images.githubusercontent.com/98660364/202970647-2f4cbff9-314a-4fa5-bb6f-23c6e43c5e4d.JPG)

### MEMORIA:
Aquí se puede observar el uso de Memoria RAM, consumida por la aplicación en funcionamiento. Se tuvo en cuenta los mismos dos puntos de referencia, sin embargo, se puede observar que en el segundo, es decir, cuando se hizo clic en la lista de coleccionistas, el uso de RAM no tuvo mayor cambio, esto se debe a que la cantidad de coleccionistas registrados en la aplicación al momento de las pruebas, era de 2.

![MEMORIA](https://user-images.githubusercontent.com/98660364/202970989-8ce95079-f044-48de-8398-ea422d11bf33.JPG)

### ENERGÍA
El uso de energía también tuvo picos significativos al tomar como puntos de referencia los mismos que en los ejemplos anteriores

![ENERGÍA](https://user-images.githubusercontent.com/98660364/202971090-4a4ebd56-9c8a-4d62-941e-ac888bd91127.JPG)






