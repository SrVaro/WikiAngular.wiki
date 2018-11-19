# Comunicación entre procesos:
Al tener diferentes componentes en una misma pantalla necesitaremos que estos se comuniquen entre si de alguna forma, para ello tenemos 3 metodos diferentes, cada uno de ellos enfoca el problema de una manera distinta y el mas optimo variara segun en la situacion que nos encontremos.

## 1. Comunicación por paso de referencia.
Esta solucion es la optima cuando los componentes que queremos comunicar estan en la misma pagina y tienen dependencia entre ellos, es decir, que uno no puede existir sin el otro.

Como ejemplo crearemos un menu superior y un boton para abrirlo y cerrarlo:





## 2. Comunicación a traves de un componente padre.
Esta solucion nos viene bien cuando es sencillo controlar el estado de un componente a traves de un padre y nos evita crear un nuevo servicio para solo un par de variables.

> <app-side-bar-toggle [sideBar]="sideBar"></app-side-bar-toggle>
> <app-side-bar #sideBar></app-side-bar>




## 3. Comunicación a traves de un servicio