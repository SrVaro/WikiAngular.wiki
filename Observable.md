# Observables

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

[tabla]

Un objeto observador puede definir cualquier combinación de estos controladores. Si no proporciona un controlador para un tipo de notificación, el observador ignora las notificaciones de ese tipo.
Suscribiendo

Una instancia observable comienza a publicar valores solo cuando alguien se suscribe a ella. Usted se suscribe llamando al método subscribe () de la instancia, pasando un objeto observador para recibir las notificaciones.

Para mostrar cómo funciona la suscripción, necesitamos crear un nuevo observable. Hay un constructor que utiliza para crear nuevas instancias, pero para ilustración, podemos usar algunos métodos de la biblioteca RxJS que crean observables simples de los tipos utilizados con frecuencia: