# HolaMundo

Proyecto de muestra en **Kotlin** usando Gradle (Kotlin DSL).

Este proyecto contiene una aplicación de consola muy simple que imprime un saludo en español.

## Estructura del proyecto

- `src/main/kotlin/` — código fuente principal.
- `src/test/kotlin/` — pruebas (vacío por defecto).
- `build.gradle.kts` — configuración de Gradle en Kotlin DSL.
- `gradlew` / `gradlew.bat` — wrapper de Gradle para ejecutar Gradle sin necesidad de instalación global.

## Ejecutar la aplicación

Desde la raíz del proyecto (donde está `gradlew`):

```sh
# Linux / macOS
./gradlew run

# Windows
gradlew.bat run
```

Deberías ver en la consola:

```
Hola, mundo Brian!
```

## Compilar

```sh
# Linux / macOS
./gradlew build

# Windows
gradlew.bat build
```

El resultado del build se encuentra en `build/libs/`.

## Personalizar el saludo

Edita `src/main/kotlin/Main.kt` y cambia el valor de la variable `name`.
