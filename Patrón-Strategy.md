# Patrón Strategy

## Propósito
El patrón _Strategy_ es un patrón de diseño para el desarrollo de software que se engloba en la familia de patrón de comportamiento.
El propósito de este patrón es el de proveer a un objeto de la posibilidad de tener un conjunto de operaciones intercambiables en cualquier momento.
Este patrón puede ser aplicado siempre que una operación determinada se pueda realizar de distintas maneras. Lo bueno de la aplicación de este patrón es que podremos variar la manera de realizar esa operación de una manera dinámica y cumpliendo el principio _open/closed_
## Estructura
![](https://upload.wikimedia.org/wikipedia/commons/3/32/Strategy_Pattern.jpg)
## Ejemplo
Tenemos una clase, la clase **Team** que representa un equipo de fútbol, el equipo tiene nombre, número de defensas, centrocampistas y delanteros y una estrategia. El equipo podrá elegir dinámicamente que estrategia quiere seguir en cada momento, la elección de una estrategia hace que la disposición del equipo (el número de jugadores por línea) cambie. 
Se debe implementar una clase abstracta o una interfaz (en el caso de mi ejemplo **TeamStrategy**) y de esta heredarán o extenderán las clases **OffensiveStrategy** o **UltraDefensiveStrategy** que cambiarán el número de jugadores por línea.
La implementación de este ejemplo se encuentra en el siguiente [enlace](https://github.com/zuldare/APAW-ECP1-JaimeHernandez/tree/master/src/main/java/strategy)