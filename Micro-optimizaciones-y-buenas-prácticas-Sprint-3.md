Para las micro-optimizaciones hicimos uso de la herramienta Lint de Android Studio.

Se realizo el análisis de código estático y se realizaron las siguientes actividades en el proyecto.

* Eliminados layouts padres innecesarios 
* Eliminados constructores redundantes 
* Eliminadas declaraciones de namespaces no utilizados 
* Eliminados textos hardcode 
* Mejoras de accesibilidad - Imágenes sin _contentDescription_ 
* Eliminados recursos no utilizados 
* Eliminados imports no utilizados 

### Resultado de las microoptimizaciones

En las siguientes imágenes se muestran la cantidad de sugerencias del análisis estático antes y después del proceso. No se realizaron ninguna de las sugerencias de typos por tratarse de palabras escritas en español y no en inglés como lo espera el IDE.

Así mismo, las sugerencias para el apartado de Java no se realizan porque la mayoría hacen referencia a los atributos de las modelos que se detectan como si no se utilizaran en la aplicación

| Antes | Después |
| ----- | ------- |
| ![Screenshot 2022-12-04 at 7 36 48 PM](https://user-images.githubusercontent.com/98676704/205525956-a74c0576-04f8-40ca-8432-2c22363fb576.png) | ![Screenshot 2022-12-04 at 8 40 03 PM](https://user-images.githubusercontent.com/98676704/205530862-234f001f-db51-4aa0-abb2-24083d54eb2b.png) |
