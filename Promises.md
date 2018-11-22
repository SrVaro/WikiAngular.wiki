Las **promesas** se utilizan para la realización de tareas asíncronas, podemos decir que son objetos de JavaScript usados para sustituir de alguna manera a los callbacks (devolución de llamada o retrollamada).

Una promesa puede tener 4 estados:
* **Pendiente:** Es su estado inicial, no se ha cumplido ni rechazado.
* **Cumplida:** La promesa se ha resuelto satisfactoriamente.
* **Rechazada:** La promesa se ha completado con un error.
* **Arreglada:** La promesa ya no está pendiente. O bien se ha cumplido, o bien se ha rechazado.


Su funcionamiento se basa en crear un objeto de JavaScript que en el futuro tendrá un valor que aún desconocemos, pero sabemos que dentro de un cierto tiempo contendrá el valor retornado.

La principal diferencia con Observable, es que las Promises esperan un solo valor y una vez reciben el valor ya no siguen en espera, sino que finalizan.

Definimos `Promise` de la siguiente forma:


```php
    var promise = new Promise((resolve, reject) => {
        setTimeout(() => {
            console.log(“Tarea asíncrona completada");
          resolve();
       }, 1000);
       });
```
   


En la definición anterior encontramos dentro de la creación de Promise las funciones `resolve` y `reject`, resolve es usada en caso favorable y reject en caso de error.

Veamos un ejemplo mediante la función `doAsyncTask()` donde definimos promise para la realización de una tarea asíncrona:


```php
    function doAsyncTask() {
      var promise = new Promise((resolve, reject) => {
        setTimeout(() => {
          console.log("Tarea asíncrona completada");
          if (error) {
            reject(‘Error en la aplicación');
          } else {
            resolve(‘Todo correcto');
          }
        }, 1000);
      });
      return promise;
    }

```

La forma que tenemos de controlar promises es mediante los métodos `then()` y `catch()`
 y se utilizan de la siguiente forma:


```php
    let error = false;
    function doAsyncTask() {
      var promise = new Promise((resolve, reject) => {
        setTimeout(() => {
          console.log("Tarea asíncrona completada");
          if (error) {
            reject(‘Error en la aplicación');
          } else {
            resolve(‘Todo correcto');
          }
        }, 1000);
      });
      return promise;
    }

```

Al usar `then()` en la primera salida por consola saldrá la opción correcta y en la segunda el error:


```php
    doAsyncTask().then(
	(val)=> console.log(val),
	(err)=> console.log(err)
    );
```


Para finalizar vamos a ver un ejemplo de manejo de errores mediante el método `catch()`:

En este ejemplo hacemos que promise sea resuelto positivamente, pero imponemos mediante `then()` que lance una excepción de error para que mediante `catch()` la muestre por consola:

```php
    let promise = Promise.resolve(‘done’);
    promise.then((val)=> console.log(val));

    Promise.resolve(‘done’)
	    .then((val) => {throw new Error(“fail”)})
	    .then((val) => console.log(val))
	    .catch((err) => console.error(err));
```