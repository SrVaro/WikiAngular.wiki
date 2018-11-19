Los observables proporcionan soporte para pasar mensajes entre editores y suscriptores en su aplicación. Los observables ofrecen beneficios significativos sobre otras técnicas para el manejo de eventos, la programación asíncrona y el manejo de múltiples valores.

Los observables son declarativos, es decir, se define una función para la publicación de valores, pero no se ejecuta hasta que un consumidor se suscribe a ella. El consumidor suscrito recibe notificaciones hasta que la función se completa o hasta que se da de baja.

Un observable puede entregar múltiples valores de cualquier tipo: literales, mensajes o eventos, según el contexto. La API para recibir valores es la misma ya sea que los valores se entreguen de forma síncrona o asíncrona. Debido a que tanto la lógica de instalación como la de desmontaje son manejadas por lo observable, el código de su aplicación solo necesita preocuparse por suscribirse para consumir valores y, cuando se hace, cancelar la suscripción. Si la secuencia fue pulsaciones de tecla, una respuesta HTTP o un temporizador de intervalo, la interfaz para escuchar valores y dejar de escuchar es la misma.

Debido a estas ventajas, los observables se utilizan ampliamente en Angular y también se recomiendan para el desarrollo de aplicaciones.

## Uso básico y términos

Como editor, creas una instancia observable que define una función de suscriptor. Esta es la función que se ejecuta cuando un consumidor llama al método subscribe (). La función de suscriptor define cómo obtener o generar valores o mensajes para ser publicados.

Para ejecutar el observable que ha creado y comenzar a recibir notificaciones, debe llamar a su método subscribe (), pasando un observador. Este es un objeto de JavaScript que define los controladores para las notificaciones que recibe. La llamada subscribe () devuelve un objeto Subscription que tiene un método unsubscribe () al que llama para dejar de recibir notificaciones.

Este es un ejemplo que muestra el modelo de uso básico al mostrar cómo se podría usar un observable para proporcionar actualizaciones de geolocalización.

## Observar actualizaciones de geolocalización.

    // Crear un observable que comenzará a escuchar las actualizaciones de geolocalización
    // cuando un consumidor se suscribe.
    const ubicaciones = new Observable((observer) => {
      // Obtener las siguientes y devoluciones de llamada de error. Estos serán pasados ​​cuando
      // el consumidor se suscribe.
      const {next, error} = observer;
      let mirarId;
     
      // La simple comprobación de la API de geolocalización proporciona valores para publicar
      if ('geolocalización' in navigator) {
        watchId = navigator.geolocation.watchPosition (siguiente, error);
      } else {
        error ('Geolocalización no disponible');
      }
     
      // Cuando el consumidor cancele la suscripción, limpie los datos listos para la próxima suscripción.
      return {unsubscribe () {navigator.geolocation.clearWatch (watchId); }};
    });
     
    // Llame a subscribe () para comenzar a escuchar las actualizaciones.
    const locationsSubscription = locations.subscribe({
       next(posición) { console.log('Current Position: ', posición); },
       error(msg) { console.log('Error Getting Location: ', msg); }
    });
     
    // Deja de escuchar la ubicación después de 10 segundos
    setTimeout (() => {locationsSubscription.unsubscribe ();}, 10000);

## Definiendo observadores

Un controlador para recibir notificaciones observables implementa la interfaz Observer. Es un objeto que define los métodos de devolución de llamada para manejar los tres tipos de notificaciones que un observable puede enviar:

### Tipo de notificación Descripción

![Tipo de notificacion](https://github.com/SrVaro/WikiAngular/blob/master/tabla_observable.jpg)

Un objeto observador puede definir cualquier combinación de estos controladores. Si no proporciona un controlador para un tipo de notificación, el observador ignora las notificaciones de ese tipo.

## Suscribiendo

Una instancia observable comienza a publicar valores solo cuando alguien se suscribe a ella. Usted se suscribe llamando al método subscribe () de la instancia, pasando un objeto observador para recibir las notificaciones.

Para mostrar cómo funciona la suscripción, necesitamos crear un nuevo observable. Hay un constructor que utiliza para crear nuevas instancias, pero para ilustración, podemos usar algunos métodos de la biblioteca RxJS que crean observables simples de los tipos utilizados con frecuencia:

* of (... items): devuelve una instancia observable que entrega de forma sincrónica los valores proporcionados como argumentos.
* from (iterable): convierte su argumento en una instancia observable. Este método se usa comúnmente para convertir una matriz en un observable.

Este es un ejemplo de creación y suscripción a un observable simple, con un observador que registra el mensaje recibido en la consola:

### Suscribirse usando observador

    // Crear observable simple que emita tres valores.
    const myObservable = of(1, 2, 3);
     
    // Crear objeto observador
    const myObserver = {
      next: x => console.log ('Observer obtuvo un next valor:' + x),
      error: err => console.error ('Observer obtuvo un error:' + err),
      complete: () => console.log ('Observer obtuvo una complete notificación'),
    };
     
    // Ejecutar con el objeto observador
    myObservable.subscribe (myObserver);
    // Logs:
    // El observador tiene un next valor: 1
    // El observador tiene un next valor: 2
    // El observador tiene un next valor: 3
    // El observador tiene una complete notificación.


Alternativamente, el método subscribe () puede aceptar definiciones de función de devolución de llamada en línea, para next, error, and complete handlers. Por ejemplo, la siguiente llamada subscribe () es la misma que especifica el observador predefinido:

### Suscripción con argumentos posicionales.

myObservable.subscribe (
  x => console.log ('Observer obtuvo el siguiente valor:' + x),
  err => console.error ('Observer obtuvo un error:' + err),
  () => console.log ('El observador recibió una notificación completa')
);

En cualquier caso, se requiere un controlador siguiente. El error y los manejadores completos son opcionales.

Tenga en cuenta que una función next () podría recibir, por ejemplo, cadenas de mensajes u objetos de eventos, valores numéricos o estructuras, según el contexto. Como término general, nos referimos a los datos publicados por un observable como un flujo. Cualquier tipo de valor puede representarse con un observable, y los valores se publican como un flujo.

## Creando observables

Utilice el constructor Observable para crear un flujo observable de cualquier tipo. El constructor toma como argumento la función de suscriptor para ejecutarse cuando se ejecuta el método subscribe () del observable. Una función de suscriptor recibe un objeto Observador y puede publicar valores en el método next () del observador.

Por ejemplo, para crear un equivalente observable al de (1, 2, 3) anterior, puedes hacer algo como esto:

### Crear observable con constructor.


    // Esta función se ejecuta cuando se llama subscribe ()
    function secuenciaSuscriptor (observador) {
      // entrega sincrónicamente 1, 2 y 3, luego completa
      observador.next(1);
      observador.next(2);
      observador.next(3);
      observador.complete ();
     
      // la función de cancelación de suscripción no necesita hacer nada en esto
      // porque los valores se entregan sincrónicamente
      return {unsubscribe () {}};
    }
     
    // Crear un nuevo observable que entregará la secuencia anterior
    const sequence = new observable (sequenceSubscriber);
     
    // ejecuta el Observable e imprime el resultado de cada notificación
    sequence.subscribe ({
      next (num) {console.log (num); }
      complete () {console.log ('secuencia terminada'); }
    });
     
    // Logs:
    // 1
    // 2
    // 3
    // secuencia terminada


Para llevar este ejemplo un poco más lejos, podemos crear un observable que publique eventos. En este ejemplo, la función subscriptor se define inline.

### Crear con la función personalizada de Evento


    function fromEvent (target, eventName) {
      return new Observable ((observador) => {
        const handler = (e) => observer.next (e);
     
        // Añadir el controlador de eventos al destino
        target.addEventListener (eventName, handler);
     
        return () => {
          // Separar el controlador de eventos del destino
          target.removeEventListener (eventName, handler);
        };
      });
    }


Ahora puede usar esta función para crear un observable que publique eventos keydown:

### Usa la función personalizada de Evento

const ESC_KEY = 27;
const nameInput = document.getElementById ('name') asHTMLInputElement;

const suscripción = fromEvent (nameInput, 'keydown')
  .subscribe ((e: KeyboardEvent) => {
    if (e.keyCode === ESC_KEY) {
      nameInput.value = '';
    }
  });

## Multidifusión // Multicasting

Un observable típico crea una nueva ejecución independiente para cada observador suscrito. Cuando un observador se suscribe, el observable conecta un controlador de eventos y entrega valores a ese observador. Cuando un segundo observador se suscribe, el observable luego conecta un nuevo controlador de eventos y entrega valores a ese segundo observador en una ejecución separada.

A veces, en lugar de iniciar una ejecución independiente para cada suscriptor, desea que cada suscripción obtenga los mismos valores, incluso si los valores ya han comenzado a emitirse. Este podría ser el caso con algo como un observable de clics en el objeto de documento.

La multidifusión es la práctica de transmitir a una lista de múltiples suscriptores en una sola ejecución. Con un observable de multidifusión, no registra múltiples escuchas en el documento, sino que reutiliza la primera escucha y envía valores a cada suscriptor.

Al crear un observable, debe determinar cómo desea que se use ese observable y si desea o no multidifundir sus valores.

Veamos un ejemplo que cuenta de 1 a 3, con un retraso de un segundo después de cada número emitido.

### Crear una secuencia retrasada


    function secuenciaSuscriptor (observador) {
      const seq = [1, 2, 3];
      let timeoutId;
     
      // Se ejecutará a través de una matriz de números, emitiendo un valor
      // por segundo hasta que llegue al final de la matriz.
      function doSequence (arr, idx) {
        timeoutId = setTimeout (() => {
          observer.next (arr [idx]);
          if (idx === arr.length - 1) {
            observer.complete ();
          } else {
            doSequence (arr, ++ idx);
          }
        }, 1000);
      }
     
      doSequence (seq, 0);
     
      // Cancelar la suscripción debe borrar el tiempo de espera para detener la ejecución
      volver {darse de baja () {
        clearTimeout (timeoutId);
      }};
    }
     
    // Crear un nuevo observable que entregará la secuencia anterior
    secuencia const = nuevo observable (sequenceSubscriber);
     
    sequence.subscribe ({
      next (num) {console.log (num); }
      complete () {console.log ('secuencia terminada'); }
    });
     
    // Logs:
    // (a 1 segundo): 1
    // (a los 2 segundos): 2
    // (a los 3 segundos): 3
    // (a 3 segundos): secuencia terminada


Tenga en cuenta que si se suscribe dos veces, habrá dos flujos separados, cada uno emitiendo valores cada segundo. Se ve algo como esto:

### Dos suscripciones

    // Suscribirse inicia el reloj, y se emitirá después de 1 segundo.
    sequence.subscribe ({
      next (num) {console.log ('1st subscribe:' + num); }
      complete () {console.log ('1ra secuencia terminada.'); }
    });
     
    // Después de 1/2 segundo, suscríbase de nuevo.
    setTimeout (() => {
      sequence.subscribe ({
        next (num) {console.log ('2nd subscribe:' + num); }
        complete () {console.log ('2da secuencia terminada.'); }
      });
    }, 500);
     
    // Logs:
    // (a 1 segundo): 1ª suscripción: 1
    // (a 1,5 segundos): 2ª suscripción: 1
    // (a los 2 segundos): 1ª suscripción: 2
    // (a los 2,5 segundos): 2ª suscripción: 2
    // (a los 3 segundos): 1ª suscripción: 3
    // (a los 3 segundos): 1ª secuencia terminada
    // (a 3.5 segundos): 2ª suscripción: 3
    // (a 3.5 segundos): 2da secuencia terminada

Cambiar lo observable para que sea multidifusión podría ser algo como esto:

### Crear un suscriptor multicast

    function multicastSequenceSubscriber () {
      const seq = [1, 2, 3];
      // Haga un seguimiento de cada observador (uno por cada suscripción activa)
      const observers = [];
      // Todavía un solo timeoutId porque solo habrá uno
      // conjunto de valores que se generan, distribuidos a cada suscriptor
      let timeoutId;
     
      // Devolver la función de suscriptor (se ejecuta cuando se suscribe ()
      // se invoca la función)
      return (observador) => {
        observers.push (observador);
        // Cuando esta es la primera suscripción, comienza la secuencia
        if (observers.length === 1) {
          timeoutId = doSequence ({
            next (val) {
              // Iterar a través de observadores y notificar todas las suscripciones
              observers.forEach (obs => obs.next (val));
            }
            completar () {
              // Notificar todas las devoluciones de llamada completas
              observers.slice (0) .forEach (obs => obs.complete ());
            }
          }, seq, 0);
        }
     
        return {
          unsubscribe() {
            // Eliminar de la matriz de observadores para que ya no se notifique
            observers.splice (observers.indexOf (observador), 1);
            // Si no hay más oyentes, haz limpieza
            if (observers.length === 0) {
              clearTimeout (timeoutId);
            }
          }
        };
      };
    }

    // Ejecutar a través de una matriz de números, emitiendo un valor
    // por segundo hasta que llegue al final de la matriz.
    function doSequence (observador, arr, idx) {
      return setTimeout (() => {
        observer.next (arr [idx]);
        if (idx === arr.length - 1) {
          observer.complete ();
        } else {
          doSequence (observador, arr, ++ idx);
        }
      }, 1000);
    }

    // Crear un nuevo observable que entregará la secuencia anterior
    const multicastSequence = new Observable (multicastSequenceSubscriber ());
     
    // Subscribe inicia el reloj, y comienza a emitir después de 1 segundo
    multicastSequence.subscribe ({
      next (num) {console.log ('1st subscribe:' + num); }
      complete () {console.log ('1ra secuencia terminada.'); }
    });
     
    // Después de 1 1/2 segundos, suscribase nuevamente (debe "perder" el primer valor).
    setTimeout (() => {
      multicastSequence.subscribe ({
        next (num) {console.log ('2nd subscribe:' + num); }
        complete () {console.log ('2da secuencia terminada.'); }
      });
    }, 1500);
     
    // Logs:
    // (a 1 segundo): 1ª suscripción: 1
    // (a los 2 segundos): 1ª suscripción: 2
    // (a los 2 segundos): 2ª suscripción: 2
    // (a los 3 segundos): 1ª suscripción: 3
    // (a los 3 segundos): 1ª secuencia terminada
    // (a los 3 segundos): 2ª suscripción: 3
    // (a los 3 segundos): 2da secuencia terminada

Los observables de multidifusión requieren un poco más de configuración, pero pueden ser útiles para ciertas aplicaciones. Más adelante veremos las herramientas que simplifican el proceso de multidifusión, permitiéndole tomar cualquier observación y hacerla multidifusión.

## Manejo de errores // Error handling

Debido a que los observables producen valores de forma asíncrona, try / catch no detectará los errores de manera efectiva. En su lugar, maneja los errores especificando una devolución de llamada de error en el observador. La producción de un error también hace que el observable limpie las suscripciones y deje de generar valores. Un observable puede producir valores (llamar a la siguiente devolución de llamada), o puede completar, llamando a la devolución de llamada completa o por error.

     myObservable.subscribe ({
       next (num) {console.log ('Next num:' + num)},
       error (err) {console.log ('Recibió un error:' + err)}
     });

El tratamiento de errores (y específicamente la recuperación de un error) se trata con más detalle en una sección posterior.