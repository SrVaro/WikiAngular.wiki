# Comunicación entre procesos:
Al tener diferentes componentes en una misma pantalla necesitaremos que estos se comuniquen entre si de alguna forma, para ello tenemos 3 metodos diferentes, cada uno de ellos enfoca el problema de una manera distinta, dependiendo del ambito en el que nos encontramos usaremos uno o otro.

## 1. Comunicación por paso de referencia.
Esta solucion es la optima cuando los componentes que queremos comunicar estan en la misma pagina y tienen dependencia entre ellos, es decir, que uno no puede existir sin el otro.

Como ejemplo crearemos un menu lateral y un boton con el que poder abrirlo y cerrarlo:

Tendremos dos componentes: un boton, y un side-bar.

La estructura del HTML sera la siguiente:

    <app-side-bar #sideBar>
    </app-side-bar> <app-side-bar-toggle [sideBar]="sideBar"></app-side-bar-toggle>

Dentro del componente del boton tendremos como Input el menu lateral y tendremos un listener para que cuando hagamos click en el boton, el componente llame a la funcion toggle() que se encuentra en el menu.

    @Input() sideBar: SideBarComponent;

    @HostListener('click')
    click() {
        this.sideBar.toggle();
    }

Dentro del componente del menu tendremos una variable booleana que nos indicara si el menu esta abierto o cerrado y una funcion que cambiara esta variable de un estado a otro

    @HostBinding('class.is-open')
    isOpen = false;
 
    toggle() {
        this.isOpen = !this.isOpen;
    }


***

## 2. Comunicación a traves de un componente padre.
Esta solucion nos viene bien cuando es sencillo controlar el estado de un componente a traves de un padre y nos evita crear un nuevo servicio para solo un par de variables.

Como ejemplo implementaremos la misma barra lateral que antes pero con este otro enfoque:

En el html de nuestra aplicacion tendremos los dos componentes 

    <app-side-bar-toggle (toggle)="toggleSideBar()"> </app-side-bar-toggle>
    <app-side-bar [isOpen]="sideBarIsOpened"> </app-side-bar>

Esta vez tendremos la variable sideBarIsOpened en el componente padre

    sideBarIsOpened = false;
 
    toggleSideBar(shouldOpen: boolean) {
        this.sideBarIsOpened = !this.sideBarIsOpened;
    }

En el componente del boton tendremos un EventEmitter para llamar a la funcion del componente padre.

    Output() toggle: EventEmitter<null> = new EventEmitter();
 
    @HostListener('click')
    click() {
        this.toggle.emit();
    }

Y finalmente en el componente del menu tendremos la variable isOpen.

    @HostBinding('class.is-open') @Input()
    isOpen = false;

## 3. Comunicación a traves de un servicio
En el caso caso de que varios componentes necesiten accder a las propiedas de otro componente necesitaremos un **servicio**.

Como ejemplo cojeremos el mismo que en los casos anteriores, pero esta vez necesitaremos accedre a nuestro menu lateral desde diferentes lugares de la aplicación.

El html de la aplicacion tendremos nuestros componentes sin mas.

    <app-side-bar-toggle></app-side-bar-toggle>
    <app-side-bar></app-side-bar>

En el componente de boton importaremos nuestro servicio y posteriormente accederemos a un metodo de este servicio al hacer click en el boton.

    constructor(
        private sideBarService: SideBarService
    ) { }
 
    @HostListener('click')
    click() {
        this.sideBarService.toggle();
    }

En el componente del menu declararemos y inicializaremos la variable isOpen en false, importaremos nuestro servicio y en el metodo OnInit subscribirimos la variable isOpen al servicio.

    @HostBinding('class.is-open')
    isOpen = false;
 
    constructor(
        private sideBarService: SideBarService
    ) { }
 
    ngOnInit() {
        this.sideBarService.change.subscribe(isOpen => {
            this.isOpen = isOpen;
        });
    }

Y por ultimo en el servicio, tendremos una variable isOpen y una funcion llamada toggle() que cambiara el valor de la variable isOpen.

    isOpen = false;
 
    @Output() change: EventEmitter<boolean> = new EventEmitter();
 
    toggle() {
        this.isOpen = !this.isOpen;
        this.change.emit(this.isOpen);
    }






