# Kata 4 – Servicio HTTP de la serie de Fibonacci

## Objetivo

Crear un servicio HTTP en Java con Javalin que recibe un número `n`, calcula los `n` primeros números de la serie de Fibonacci y los devuelve en formato JSON, separando la lógica (`architecture`) de las librerías externas (`infrastructure`) mediante puertos y adaptadores.

## Cómo compilar y ejecutar

Abrir el proyecto en IntelliJ IDEA como proyecto Maven y ejecutar la clase `Main`. El servicio arranca en el puerto 8080. Después, abrir en el navegador `http://localhost:8080/fibonacci?n=10`.

## Dependencias y versiones de JDK

* JDK 26
* Javalin 7.2.4
* Gson 2.15.0

## Estructura y clases principales

* `architecture.model.Series`: modelo inmutable que guarda la serie de números; `put` devuelve una serie nueva con el valor añadido.
* `architecture.SeriesCalculator`: interfaz que calcula una serie a partir de `n`.
* `architecture.domain.FibonacciSeriesCalculator`: implementa `SeriesCalculator` y genera la serie de Fibonacci.
* `architecture.ports.SeriesSerializer`: puerto que convierte una `Series` en texto.
* `infrastructure.adapters.JsonSeriesSerializer`: adaptador que serializa la serie a JSON con Gson.
* `architecture.UseCase`: interfaz genérica de caso de uso (texto de entrada → texto de salida).
* `architecture.usecases.CalculateFibonacciSeriesUseCase`: convierte la entrada en número, calcula la serie y la serializa.
* `Main`: arranca Javalin, registra la ruta `/fibonacci` y devuelve el resultado del caso de uso.

## Ejemplo de entrada y salida

Entrada:

```
GET http://localhost:8080/fibonacci?n=10
```

Salida:

```
[0,1,1,2,3,5,8,13,21,34]
```

## Repeticiones

La kata se ha repetido tres veces, escribiendo el código desde cero en cada una:

* `develop`: versión base, con el endpoint `/fibonacci`.
* `develop-2`: variación: el endpoint pasa a ser `/series/fibonacci`.
* `develop-3`: misma versión que `develop`.

La versión final está en `master`.

## Verificación

* Entrada correcta: con `n=10` se devuelven los 10 primeros números de la serie.
* Un solo valor: con `n=1` la salida es `[0]`.
* Serie vacía: con `n=0` la salida es `[]`.
* En `develop-2` la ruta antigua `/fibonacci` ya no responde y la nueva `/series/fibonacci` devuelve la misma serie.
* Cambiar el formato de salida no obliga a cambiar el caso de uso, porque recibe el puerto `SeriesSerializer` y no la clase de Gson.

## Vídeo

[Enlace al vídeo](PEGAR_AQUI_EL_ENLACE)