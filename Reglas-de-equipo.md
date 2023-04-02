### Acuerdos

| Acción                                              | Quién | Cuándo                                                                                                       | Dónde                                |
| --------------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| Clonación del repositorio                           | Todos | Al iniciar el proyecto                                                                                       | En el espacio de trabajo de cada uno |
| Creación de ramas feature                           | Todos | Durante cada semana al empezar el desarrollo de las actividades                                              | En el repositorio remoto             |
| Creación de ramas release                           | Todos | Al finalizar el desarrollo de una nueva version                                                              | En el repositorio remoto             |
| Actualización de ramas feature                      | Todos | Durante cada semana cuando se considere necesario incluir una nueva versión en el feature                    | En el repositorio local y remoto     |
| Integración de ramas feature en develop             | Todos | Al finalizar el desarrollo de la actividad propuesta en el feature                                           | En el repositorio remoto             |
| Integración de ramas release en master y en develop | Todos | Al finalizar la revisión y pruebas de la nueva version del proyecto                                          | En el repositorio remoto             |
| Creación de ramas hotfix                            | Todos | Durante cada semana al detectar un error en la versión disponible en la rama main                            | En el repositorio remoto             |
| Actualización de ramas hotfix                       | Todos | Durante cada semana cuando se considere necesario incluir una nueva versión en el hotfix                     | En el repositorio local y remoto     |
| Integración de ramas hotfix                         | Todos | Al finalizar la corrección del error trabajado en el hotfix                                                  | En el repositorio remoto             |
| Actualización del repositorio                       | Todos | Tras informar una nueva versión en el repositorio en cualquiera de las ramas o cuando se considere necesario | En el repositorio local              |
| Solución de conflictos                              | Todos | Cuando sea que se presenten conflictos al tratar de integrar alguna rama feature o hotfix en main            | En el repositorio remoto             |

### Flujo de trabajo

#### Repositorio

| Nombre                  | Ubicación                                          | Propósito                                                                 |
| ----------------------- | -------------------------------------------------- | ------------------------------------------------------------------------- |
| MISW4203-202312-Vinilos | https://github.com/dctafur/MISW4203-202312-Vinilos | Utilizado para el control de versiones del proyecto durante el desarrollo |


#### Ramas

| Nombre rama | Propósito                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| main        | Esta única rama contiene las últimas versiones del proyecto tras finalizar cada sprint                                          |
| develop     | Esta única rama integra las nuevas funcionalidades del proyecto                                                                 |
| release     | Cada una de estas ramas es temporal y contiene la integración y pruebas de una nueva versión                                    |
| feature     | Cada una de estas ramas es temporal y contiene la implementación de las nuevas funcionalidades asignadas a cada uno             |
| hotfix      | Cada una de estas ramas es temporal y contiene la corrección de errores encontrados después de integrar los desarrollos en main |

