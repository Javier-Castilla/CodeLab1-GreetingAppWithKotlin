# Codelab 1 - Introducción a Jetpack Compose

Este proyecto es una aplicación sencilla desarrollada en **Kotlin** que utiliza **Jetpack Compose** para construir interfaces de usuario declarativas en Android.  
Forma parte del primer *Codelab* del curso de Desarrollo de Aplicaciones Móviles (ULPGC).

## Descripción del ejercicio

El objetivo de este ejercicio es familiarizarse con los conceptos básicos de **Compose**, como:

- El uso de funciones **@Composable** para definir elementos de la interfaz.
- La gestión del **estado** con `remember` y `mutableStateOf`.
- La aplicación de **temas**, **modificadores** y **layouts** como `Column` o `Surface`.
- La interacción con el usuario mediante componentes como **Button** y **Text**.

## Funcionamiento de la aplicación

La aplicación muestra un texto inicial con el mensaje:

> "Hello! My name is Javier"

Debajo del texto aparece un botón con la etiqueta:

> "Press me"

Al pulsar el botón, el texto cambia dinámicamente a:

> "¡Botón pulsado!"

Esto demuestra el funcionamiento **reactivo** de Compose: la interfaz se actualiza automáticamente cuando el estado (`message.value`) cambia.

## Aspectos interesantes del ejercicio

- Se emplea `remember` y `mutableStateOf` para **recordar y actualizar el estado** dentro de una función composable sin necesidad de gestión de estado externa.
- El uso de `Modifier` permite personalizar fácilmente la interfaz (alineación, relleno, ancho, color, etc.).
- Se integra la estructura `Scaffold`, que ofrece una base para pantallas con componentes comunes (AppBar, FloatingActionButton, etc.).
- La función `@Preview` facilita la **vista previa en tiempo real** desde Android Studio, sin necesidad de ejecutar la app en un emulador.
- Se aplica el tema `CodeLab1Theme`, demostrando cómo los temas pueden unificar el diseño de toda la aplicación.

## Tecnologías utilizadas

- Kotlin
- Jetpack Compose
- Material 3
- Android Studio / Gradle

## Ejecución

1. Clonar el repositorio o importar el proyecto en Android Studio.
2. Ejecutar la aplicación en un emulador o dispositivo físico.
3. Pulsar el botón y observar cómo cambia el mensaje.

## Autor

**Javier Castilla Moreno**  
Universidad de Las Palmas de Gran Canaria (ULPGC)  
Curso: Programación de Aplicaciones Móviles Nativas — Codelab 1
