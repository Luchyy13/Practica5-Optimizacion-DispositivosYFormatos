# Optimización escenario cafetería VR en Unreal
## Entorno utilizado
Para esta práctica he utilizado un escenario de una cafetería descargado de FAB.

Nombre del escenario: Coffee Shop Environment ( Coffee Shop Coffee Shop Coffee Shop Interior 3D Cafe )

Enlace de FAB: https://fab.com/s/0673d885a064



## Métrica	Antes	Después

| Métrica | Antes | Después |
|---|---|---|
| Frame | 16.67 ms | 16.67 ms |
| Game | 8.72 ms | 10.57 ms |
| Draw | 4.47 ms | 0.00 ms |
| RHIT | 2.67 ms | 0.18 ms |
| GPU Time | 8.26 ms | 8.00 ms |
| Input | 28.57 ms | 80.23 ms |
| Mem | 4.20 GB | 1.93 GB |
| VRam | 1.21 GB / 3.29 GB | 2.36 GB / 3.29 GB |
| RenderRes | 97.5% (1170x788) | 97.5% (1170x788) |
| Draws | 943 | 845 |
| Prims | 674.7K | 361.2K |

## Técnicas de optimización aplicadas
Iluminación
He cambiado todas las luces del escenario a estáticas, ya que al ser interior no es necesario que la iluminación cambie.

### Resolución de texturas
He revisado las texturas del escenario y he reducido a la mitad la resolución de aquellas que ocupaban más de 5000 KB. En este caso eran principalmente normal maps.

### Fusión de modelos (Merge Actors)
He utilizado la herramienta Merge Actors, para fusionar varios objetos en grupos, como las mesas con los saleros y sillas, 
tubos de la parte superior del texto o botellas de vino que hay de decoración en las paredes de la cafetería, platos apilados que los he juntado etc.
Esto es util para disiminuir el número de objetos y disminuir las draw calls.

### Niveles de detalle (LODs)
En esta práctica no he modificado ni creado nuevos LODs, ya que el escenario es un espacio interior relativamente pequeño.

## Comparación visual
A continuación, se muestran capturas del escenario antes y después de aplicar las optimizaciones. Ambas están tomadas desde el mismo punto de vista para poder comparar los cambios.


## Antes de la optimización
![Comparativa](./Imagenes/SinOptimizacion.png)

## Después de la optimización
![Comparativa](./Imagenes/si.png)


