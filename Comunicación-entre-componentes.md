# Comunicación entre procesos:
Al tener diferentes componentes en una misma pantalla necesitaremos que estos se comuniquen entre si de alguna forma, para ello tenemos 3 métodos diferentes, cada uno de ellos enfoca el problema de una manera distinta, dependiendo del ámbito en el que nos encontramos usaremos uno o otro.

## 1. Comunicación por paso de referencia.
Esta solución es la optima cuando los componentes que queremos comunicar están en la misma pagina y tienen dependencia entre ellos, es decir, que uno no puede existir sin el otro.

Como ejemplo crearemos un menú lateral y un botón con el que poder abrirlo y cerrarlo:

Tendremos dos componentes: un botón, y un el menú.

El HTML de la aplicacion sera el siguiente:

    <app-side-bar #sideBar>
    </app-side-bar> <app-side-bar-toggle [sideBar]="sideBar"></app-side-bar-toggle>

Dentro del componente del botón tendremos como Input el menú lateral y un listener para que cuando hagamos click en el botón, el componente llame a la función toggle() que se encuentra en el menú, al cual podemos acceder gracias al Input.

    @Input() sideBar: SideBarComponent;

    @HostListener('click')
    click() {
        this.sideBar.toggle();
    }

Dentro del componente del menú tendremos una variable booleana que nos indicara si el menú esta abierto o cerrado y una función que cambiara esta variable de un estado a otro.

    @HostBinding('class.is-open')
    isOpen = false;
 
    toggle() {
        this.isOpen = !this.isOpen;
    }


***

## 2. Comunicación a través de un componente padre.
Esta solución nos viene bien cuando es sencillo controlar el estado de un componente a través de un padre y nos evita crear un nuevo servicio para solo un par de variables.

En el HTML de nuestra aplicación estará formado.

    <app-side-bar-toggle (toggle)="toggleSideBar()"> </app-side-bar-toggle>
    <app-side-bar [isOpen]="sideBarIsOpened"> </app-side-bar>

Esta vez tendremos una variable sideBarIsOpened en el componente padre.

    sideBarIsOpened = false;

    toggleSideBar(shouldOpen: boolean) {
        this.sideBarIsOpened = !this.sideBarIsOpened;
    }

En el componente del botón tendremos un EventEmitter para llamar a la función del componente padre.

    Output() toggle: EventEmitter<null> = new EventEmitter();
 
    @HostListener('click')
    click() {
        this.toggle.emit();
    }

Y finalmente en el componente del menú tendremos la variable isOpen.

    @HostBinding('class.is-open') @Input()
    isOpen = false;

## 3. Comunicación a través de un servicio
En el caso caso de que varios componentes necesiten acceder a las propiedades de otro componente necesitaremos un **servicio**.

El HTML de la aplicación tendremos nuestros componentes sin mas.

    <app-side-bar-toggle></app-side-bar-toggle>
    <app-side-bar></app-side-bar>

En el componente de botón declaramos nuestro servicio y posteriormente accederemos al método del mismo al hacer click en el botón.

    constructor(
        private sideBarService: SideBarService
    ) { }
 
    @HostListener('click')
    click() {
        this.sideBarService.toggle();
    }

En el componente del menú declararemos y inicializaremos la variable isOpen en false, importaremos nuestro servicio y en el método OnInit subscribiremos la variable isOpen al servicio.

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

Y por ultimo en el servicio, tendremos una variable isOpen y una función llamada toggle() que cambiara el valor de la variable isOpen.

    isOpen = false;
 
    @Output() change: EventEmitter<boolean> = new EventEmitter();
 
    toggle() {
        this.isOpen = !this.isOpen;
        this.change.emit(this.isOpen);
    }






