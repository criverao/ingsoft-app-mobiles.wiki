Para las micro-optimizaciones hicimos uso de la herramienta lint de Android Studio.

Se realizo el análisis de código estático y se realizaron las siguientes actividades en el proyecto.

* Eliminados constructores redundantes 
* Eliminadas declaraciones de namespaces no utilizados 
* Eliminados label redundante del manifest 
* Eliminados textos hardcode 
* Mejoras de accesibilidad 
* Eliminados recursos no utilizados 
* Eliminados imports no utilizados 

### Resultado de las microoptimizaciones

En las siguientes imágenes se muestran la cantidad de sugerencias del análisis estático antes y después del proceso. No se realizaron ninguna de las sugerencias de typos por tratarse de palabras escritas en español y no en inglés como lo espera el IDE.

Así mismo, las sugerencias para el apartado de Java no se realizan porque la mayoría hacen referencia a los atributos de las modelos que se detectan como si no se utilizaran en la aplicación

| Antes | Después |
| ----- | ------- |
| ![Screenshot 2022-11-20 at 11 38 18 PM](https://user-images.githubusercontent.com/98676704/202966849-3b936107-e63f-45de-8527-193d5f292d27.png) | ![Screenshot 2022-11-20 at 11 36 43 PM](https://user-images.githubusercontent.com/98676704/202966704-16fa26e7-da46-4c06-a98f-f11f3b5507b7.png) |
