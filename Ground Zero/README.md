**INF2236 - PROGRAMACIÓN AVANZADA (2° SEMESTRE 2025)**

**PONTIFICIA UNIVERSIDAD CATÓLICA DE VALPARAÍSO**

---

# Ground Zero

<img width="1600" height="900" alt="FondoMenu" src="https://github.com/user-attachments/assets/1fb82255-2ed9-4ed0-8ab6-fdf63069e3f1" />

## Descripción

**Ground Zero** es un videojuego de disparos con vista cenital (_top-down shooter_) centrado en supervivencia por hordas y ambientado en un escenario postapocalíptico. El jugador asume el rol de un superviviente que debe enfrentarse a oleadas crecientes de enemigos para mantenerse con vida el mayor tiempo posible.

## Autores

- **Sebastián Garay Núñez** — Ingeniería en Informática, Pontificia Universidad Católica de Valparaíso
- **Benjamín Lazcano** — Ingeniería en Informática, Pontificia Universidad Católica de Valparaíso
- **Vicente Olguín** — Ingeniería en Informática, Pontificia Universidad Católica de Valparaíso

## Objetivos y elementos del juego

El objetivo es sobrevivir la mayor cantidad de rondas eliminando hordas de enemigos; en cada ronda aumenta tanto la cantidad como la dificultad de los zombies.

- **Superviviente:** Personaje controlado por el jugador. Posee un número limitado de vidas y comienza equipado con una pistola.
- **Zombie:** Enemigo estándar con comportamiento de persecución directa hacia el superviviente.
- **Acechador:** Enemigo más resistente y rápido que se desplaza de forma errática por el mapa (rebotando en los bordes).
- **Pistola:** Arma inicial con alta cadencia de disparo y daño moderado.
- **Escopeta:** Arma desbloqueable al alcanzar cierto puntaje; tiene menor cadencia, pero dispara múltiples proyectiles con dispersión.

## Controles

- **Movimiento:** Teclas de flecha (`↑`, `↓`, `←`, `→`) para mover y orientar al personaje.
- **Disparar:** Barra espaciadora (`Espacio`) para disparar el arma equipada en la dirección actual.

## Tecnologías utilizadas

- **Java:** JDK 11 (`sourceCompatibility`) y JDK 17+ (requerido para compilación).
- **libGDX:** Framework principal para el desarrollo del videojuego.
- **Gradle:** Gestor de dependencias y automatización de compilación.
- **Eclipse IDE:** Entorno de desarrollo principal.

## Estructura del proyecto

- **`core/`**: Lógica principal del juego (entidades, pantallas y diseño orientado a objetos).
- **`lwjgl3/`**: Módulo de escritorio (_Desktop_) que contiene el lanzador `DesktopLauncher.java`.
- **`build.gradle`**: Configuración de Gradle y dependencias del proyecto.

## Requisitos

- **JDK 17 o superior** instalado (necesario para que Gradle compile el proyecto; el código fuente es compatible desde JDK 11).
- **Opcional:** Un IDE con soporte para Gradle (**Eclipse** o **IntelliJ IDEA**).

## Cómo compilar y ejecutar

1. Clona este repositorio y entra a la carpeta del proyecto:

   ```bash
   git clone https://github.com/sebagarayn/INF2236_Programacion_Avanzada.git
   cd INF2236_Programacion_Avanzada
   cd "Ground Zero"
   ```

2. Ejecuta el juego usando una de estas dos opciones:
   - **Opción A — Desde la terminal (Gradle Wrapper):**
     - Windows (PowerShell / CMD):
       ```bash
       .\gradlew.bat lwjgl3:run
       ```
     - Linux / macOS:
       ```bash
       ./gradlew lwjgl3:run
       ```

   - **Opción B — Desde un IDE (Eclipse o IntelliJ IDEA):**
     1. Abre tu IDE y selecciona `File` -> `Import...` -> `Gradle` -> **`Existing Gradle Project`**.
     2. Selecciona la carpeta `Ground Zero` dentro de `INF2236_Programacion_Avanzada`.
     3. Espera a que se descarguen las dependencias automáticamente.
     4. En el explorador del proyecto, entra al módulo `lwjgl3` y ejecuta **`DesktopLauncher.java`**.

## Fecha de desarrollo

- **Versión 1.0 (Fase 1):** 30/10/2025
