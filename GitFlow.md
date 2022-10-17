## Repositorios

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
| MISW4201-202214-Backend-Grupo27 | https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Backend-Grupo27  | Repositorio Backend del proyecto   |
| MISW4201-202214-Frontend-Grupo27 | https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Frontend-Grupo27  | Repositorio Front-end del proyecto |

  
## Ramas
  
|Nombre rama   |Propósito   |
|---|---|
|Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Develop   | En esta rama se integran los cambios desarrollados en cada rama feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Convenciones de nombramiento para ramas Feature

Las ramas feature se deben crear con la siguiente estructura:

`feature-` + identificador Jira (sin guión separador) + `-` + Título de la HU reemplazando espacios por guiones

Ejemplo: `feature-ep17-ver-detalle-de-evento`

## Flujo

![gitflow](https://user-images.githubusercontent.com/98676704/187012928-644818d6-f3cb-4923-b56c-e42ea12dfc5f.jpg)

### Integración continua

#### * Integración de ramas _feature_ con _develop_

Para el proyecto de Python (_backend_), se creó el flujo de integración continua que hace automáticamente el merge de las ramas _feature_ en la rama _develop_. Para que el _script_ se ejecute automáticamente, se deben cumplir dos condiciones:

1. Seguir la convención establecida para el nombre de la rama, la cual debe empezar con `feature-`.
2. Al finalizar el trabajo en la rama, el último _commit_ debe llevar el texto `(Terminada)`, preferiblemente al final del título. Por ejemplo:

`Corregir prueba unitaria de obtener carreras (Terminada)`

#### * Creación de _Release_ y fusión con rama _main_

Para la creación automática de un nuevo _release_, se deben cumplir las dos siguientes condiciones:

1. Se debe hacer push a la rama _develop_. Se debe crear o actualizar el archivo `version.txt` con la nueva versión que se desea crear y hacer push de estos cambios. 
2. El título del _commit_ debe contener el texto `(Release)`. Por ejemplo:

`Agregar workflow para creación de release e integración con master (Release)`
  
## Acuerdos
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).

| Acción                                                                    | Quién                         | Cuándo                                                                                                                                                         | Dónde                    |
| ------------------------------------------------------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| Clonar repositorio remoto                                                  | Cada miembro del equipo       | Semana 3                                                                                                                                                      | Repositorio Local        |
| Actualizar Repositorio Local con los cambios del repositorio centralizado | Cada miembro del equipo       | Todos los días al momento de iniciar a trabajar en los desarrollos asignados                                                                                   | Repositorio Local        |
| Actualizar Repositorio Local con los cambios del repositorio centralizado | Cada miembro del equipo       | Antes de realizar un Pull sobre el repositorio centralizado.                                                                                                   | Repositorio Local        |
| Integración de cambios del repositorio local al repositorio centralizado  | Cada miembro del equipo       | Luego de finalizar una historia de usuario,  hacer pull del repositorio centralizado y ejecución del set de pruebas para validar la consistencia de la versión | Repositorio Centralizado |
| Crear la rama _feature_ correspondiente a cada HU desde la rama _develop_ | Cada miembro responsable de la HU | Al inicio del desarrollo de la HU | Repositorio Local |
| Hacer el merge con la rama _develop_ cuando el desarrollo de la rama _feature_ esté completado | Cada miembro responsable de la HU | Al finalizar el desarrollo de la HU | Repositorio Centralizado |
| Reunión de validación de merge | Todos los miembros del equipo | Si al momento de hacer un pull se genera algún conflicto entre los archivos                                                                                    | Virtual |
                                               