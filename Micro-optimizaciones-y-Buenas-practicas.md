# Micro-optimizaciones

Las micro-optimizaciones del Sprint 3, se hicieron sobre la marcha en el proceso de desarrollo por cada uno de los integrantes, en las historias de usuario individuales y al final en una rama aparte, después de que todas las funcionalidades fueron integradas sin errores en la rama develop.

El equipo se centró en resolver la mayor cantidad de errores encontrados y que quedaron sin solucionar del Sprint pasado, como son la eliminación de Imports innecesarios, recursos no utilizados, reutilización de variables sin afectar el funcionamiento normal de la aplicación, constructores redundantes, con el fin de mejorar el desempeño y optimizar el uso de recursos como la memoria RAM.

En las siguientes imágenes se muestran la cantidad de sugerencias del análisis estático antes y después del proceso. 

![image](https://user-images.githubusercontent.com/98660364/205525202-b08075ae-ad0f-4add-a925-60c78e2b807f.png)

| Antes | Después |
|-------|---------|
| ![image](https://user-images.githubusercontent.com/98660364/205526702-01548ffe-33b0-460b-aca8-6c39c972270b.png) | ![image](https://user-images.githubusercontent.com/98660364/205533823-9fac5be1-ed41-422f-9bea-e6409255c696.png) |

### Resultados de las micro-optimizaciones:

No se realizaron ninguna de las sugerencias de typos por tratarse de palabras escritas en español y no en inglés como lo espera el IDE.

Así mismo, la mayoría de las sugerencias para el apartado de Java no se realizan porque la mayoría hacen referencia a los atributos de las modelos que se detectan como si no se utilizaran en la aplicación

Se logró disminuir en un 12.18% los Warnings totales presentados, eliminando 39 de estos, pasando de 320 a 281
Se logró disminuir en un 33.3% los warnings de la categoría Android, pasando de 18 a 12
En la categoría de Java, se disminuyeron 4 warnings
Por último, en los warnings correspondientes al apartadode Kotlin, se logró disminuir la cantidad en un 55.7%, pasando de 52 a 23

# Uso de las buenas prácticas

En el transcurso del Sprint 3, se continuó con el uso de las buenas prácticas vistas, con el fin de optimizar el uso de memoria y prevenir ANRs como los siguientes:
* Se actualizó la versión de la librería Picasso, teniendo en cuenta que esta es quien administra el reciclado de imágenes, las transforma con un uso de memoria mínimo y también se encarga de realizarles el caching automático de memoria y disco
* Se aplicó la técnica de Caching, con el fin de reducir las peticiones realizadas en el cambio de pestañas (Álbumes, Artistas y Coleccionistas)
* Se implementó el uso de Corrutinas en lugares de la aplicación en donde se encuentra mayor cantidad de ítems, como es el caso de los Artistas y los Álbumes.

