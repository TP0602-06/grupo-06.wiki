Las reglas son los elementos que nos permitirán definir los objetivos de los juegos. Cada juego estará formado por un conjunto de estar reglas. La evaluación de este conjunto de reglar permitirá definir si se alcanzo el objetivo del juego.
Cada regla actuara sobre una región o conjunto de nodos. Se considerara valida solo si todos los nodos de la región cumplen con la condición de la regla.

## Reglas aritméticas
Este conjunto de reglas realizara validaciones del tipo aritmético.

### AdditionRule
Esta regla validara que la suma de los contenidos de los nodos de la región sobre la que aplica concuerde con un valor determinado.

### MultiplicationRule
Esta regla validara que el producto de los contenidos de los nodos de la región sobre la que aplica concuerde con un valor determinado.

## Reglas de ciclos
Este conjunto de reglas realizara validaciones sobre grafos cerrados.

### ConsecutiveNumbersChainRule
Esta regla verifica que las cadenas de celdas estén formadas por números consecutivos.

### EdgesInternalToRegionCountRule
Esta regla verifica la cantidad de aristas internas en una región sea un cierto numero. 

### NoCycleRule
Esta regla validara que no haya ningún ciclo o camino cerrado en la región sobre la que aplica.

### NoNotVisitedAdjacentNodesInSameRegionRule
Esta regla verifica que no exista dos nodos adyacentes no visitado (sin ninguna arista) en una misma región.

### OneCycleRule
Esta regla validara que exista un único ciclo o camino cerrado en la región sobre la que aplica.

### RegionVisitedAtMostOnceRule
Esta regla validara que todos los nodos de la región tengan como máximo una arista.

### RegionVisitedCountRule
Esta regla validara que todos los nodos de la región tengan una cantidad determinada de aristas.

## Reglas de condición de nodos
### AdjacentRule
Esta regla validara que todos los nodos de la región estén relacionados con una lista de nodos.

### NodeEdgelistCountRule
Esta regla validara que todos los nodos de la región tengan una cantidad determinada de aristas.

### ValidInputValueRule
Esta regla validara que el contendido de todos los nodos de la región sobre la que aplica se encuentren dentro de un conjunto de valores.

## Reglas de Region
### ConsecutiveNumbersRule
Esta regla validara que todos los nodos de la región tengan valores numéricos consecutivos.

### DistanceBetweenDuplicatesRule
Esta regla validara que los nodos duplicados de la región estén a una distancia igual o mayor al valor del nodo duplicado. La distancia se mide en base a el orden de los nodos en la región.

### NoDuplicatesRule
Esta regla validara que no haya contendido repetido en los nodos de la región sobre la que aplica.

### NonEmptyRegionRule
Esta regla validara que todos los nodos de la región sobre la que aplica tengan un contenido asignado.