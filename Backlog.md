### Backlog

| Identificador  | Nombre                                                 | Descripción                                                                                                  | Puntos de HU |
| -------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------ |
| [HU001](HU001) | Consultar catálogo de álbumes                          | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan       | 8            |
| [HU002](HU002) | Consultar la información detallada de un álbum         | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él                | 5            |
| [HU003](HU003) | Consultar el listado de artistas                       | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan               | 5            |
| [HU004](HU004) | Consultar la información detallada de un artista       | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él              | 5            |
| [HU005](HU005) | Consultar listado de coleccionistas                    | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese | 5            |
| [HU006](HU006) | Consultar la información detallada de un coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales           | 5            |
| [HU007](HU007) | Crear un álbum                                         | Como coleccionista quiero agregar un albúm al listado                                                        | 8            |
| [HU011](HU011) | Agregar álbum a coleccionista                          | Como coleccionista quiero agrregar un álbum para poder venderlo o intercambiarlo                             | 8            |

### Definición de puntos de historia y priorización

Se establece la HU001 como historia base y se estima que su esfuerzo corresponde a 8 puntos de historia dado que los requerimientos son suficientemente retadores en curva de aprendizaje y detalles visuales base para los demás desarrollos que requieren un esfuerzo mayor teniendo en cuenta el nivel de conocimientos de los integrantes del grupo.

La asignación de historias en los sprints se dá basada en el nivel de dependencia que tienen entre sí los desarrollos, de esta manera podemos concluir que:
- La HU006 depende de la HU005
- La HU011 depende de la HU006
- La HU004 depende de la HU003
- La HU002 depende de la HU001

### Sprints de desarrollo

| Sprint   | Historias de usuario a desarrollar                                        |
| -------- | ------------------------------------------------------------------------- |
| Sprint 1 | [HU001](HU001) -	Consultar catálogo de álbumes                          |
|          | [HU005](HU005) -	Consultar listado de coleccionistas                    |
| Sprint 2 | [HU003](HU003) -	Consultar el listado de artistas                       |
|          | [HU006](HU006) -	Consultar la información detallada de un coleccionista |
|          | [HU007](HU007) -	Crear un álbum                                         |
| Sprint 3 | [HU002](HU002) -	Consultar la información detallada de un álbum         |
|          | [HU004](HU004) -	Consultar la información detallada de un artista       |
|          | [HU011](HU011) -	Agregar álbum a coleccionista                          |

