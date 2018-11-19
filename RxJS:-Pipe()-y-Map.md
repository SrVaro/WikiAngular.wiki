# RXJS

RxJS (Reactive Extensions for JavaScript) es una librería que se utiliza para hacer programación reactiva y obtener resultados asíncronos en nuestra aplicación.
Esta librería nos proporciona una gran cantidad de funciones para crear y trabajar con "observables".

## Operadores
RxJS hace uso de muchos operadores como **map(), filter(), concat(), flatMap().**
Para nuestros proyectos vamos a hacer uso de RxJS 6, que es la versión más actualizada y esta nueva versión ha añadido la necesidad de usar la función **pipe()** para utilizar los operadores de esta librería, y así combinar múltiples operadores en una sola función.

### ¿Cómo se usa?
A continuación vamos a ver varios códigos de ejemplo de como podemos acceder a estos operadores y añadir funciones asíncronas a nuestra aplicación.

Para poder usar los operadores debemos de importarlos en nuestro componente de la siguiente manera: 

`import { map, take } from 'rxjs/operators';`

Este sería un código de ejemplo de como ser usaría el operador "map" en una función:

`myObservable.pipe(map(data => data * 2)).subscribe(...);
`

Este sería un ejemplo de un método en la cual la función **pipe()** hace uso de varios operadores:

`myObservable.pipe(map(data => data * 2), switchMap(...), throttle(...))
  .subscribe(...);
`

Y así hacemos uso de unas de las gran ventajas que nos proporciona la función **pipe()** para usar varios operadores.