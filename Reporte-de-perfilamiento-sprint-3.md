Pruebas de Perfilamiento
Se observó el funcionamiento de la aplicación en 3 dispositivos diferentes, con el fin de tener una visión amplia de la aplicación y del correcto funcionamiento de la misma.

1. Redmi Node 11 Android 10 Físico
2. Nexus 6 API 31 Android S Virtual
3. Xiaomi Poco X3 Android 12 Físico

Posteriormente se observaron los resultados y se compararon las gráficas proporcionadas por el Profiler

_**Nota: Se debe tener en cuenta que antes de ejecutar cada una de las pruebas para las historias de usuario relacionadas, se eliminó la caché del equipo, con el fin de medir el esfuerzo que debe hacer el dispositivo la primera vez que inicie Vinilos. Esto, sabiendo que para las demás veces, el esfuerzo será menor, de acuerdo con las buenas prácticas para uso de memoria y desempeño como el Caching**_

|HU|Descripción|Observaciones|
|:----|:----|:----|
|HU02|Se ingresa a la vista de consulta detallada de un álbum|No se observa un aumento considerable en en uso de CPU o algún posible pico brusco de memoria. Todo el esfuerzo recae en el inicio de la aplicación|
|HU04|Se ingresa a la vista de consulta detallada de un Artista|Se observa un pico de memoria cuando se hace clic sobre un Artista, teniendo en cuenta que debe mostrar todos los detalles recibidos de la API. También se nota un aumento considerable en el uso de Red, de acuerdo a la petición realizada y el peso de las imágenes|
|HU05|Se ingresa a la lista de coleccionistas|Se observa un aumento en el uso de RAM y Red, pero no muy elevado, teniendo en cuenta que solo se contaba con una lista de dos coleccionistas solamente.|
|HU06|Se ingresa a la lista detallada de un coleccionista|No se observa un aumento considerable en el uso de RAM. Se observa un aumento en el uso de CPU y RED.|
|HU07|Se ingresa a la opción de crear un álbum y se ingresan los datos |Se observa un aumento bastante considerable en el uso energético, en el momento en el que se están ingresando los datos en el formulario de creación. |
|HU07|Se presiona el botón de Crear Álbum, después de haber ingresado los datos |No se observa un ningún posible retraso de memoria. Se observa un aumento en la actividad de CPU y Red al dar en la opción de Crear luego de haber ingresado los datos|
|HU08|Se ingresa a la opción de crear una canción para asociarla con un álbum, ingresando los datos y presionando el botón de Crear | Se observa un aumento en el gasto de energía del dispositivo, en el momento en el que se están llenando los datos del formulario. No se observa un ningún posible retraso de memoria. Se observa un aumento en la actividad de CPU y Red al dar en la opción de Crear luego de haber ingresado los datos |

Se pueden ver los pantallazos tomados para cada una de las historias de usuario de este Sprint, en el siguiente [documento](https://uniandes-my.sharepoint.com/:b:/g/personal/c_riverao_uniandes_edu_co/ETChkANYcIBLiVRRsRPMhGEBmXBsX_EYgkRcFEB88EtJyw?e=6CYAEz)

## Conclusiones e Issue
La aplicación se ve afectada en aspectos como la Memoria y Red cuando las listas de items tienden a ser grandes en cualquiera de las vistas, o cuando las imágenes son de alta resolución, por tal motivo se implementaron buenas prácticas para el consumo de memoria, las cuales se explicaron en el apartado correspondiente, como por ejemplo:

* Se redijo la cantidad de peticiones aplicando una táctica de caching que se realizan sobre todo entre cambios de pestañas y en la vista detallada de un ítem, con el fin de no hacer una nueva petición al servidor cada que se pase por una pestaña, por la cual ya se había pasado.
* Se optimizó el uso de imágenes en las listas en tamaño, teniendo una en baja resolución para la miniatura y otra de alta resolución para la vista detallada de cada ítem, se usó la librería Picasso
* Se aplicó corrutinas en las listas donde se tenía una gran cantidad de Items como Artistas y Álbumes.



