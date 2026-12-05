**INF2236 - PROGRAMACIÓN AVANZADA (2° SEMESTRE 2025)**

**PONTIFICIA UNIVERSIDAD CATÓLICA DE VALPARAÍSO**

---

# Sistema de Gestión de Servicios de Cuidados de Mascotas

## Descripción

Aplicación de consola desarrollada en Java que modela la gestión de un centro de cuidados para mascotas. Permite administrar el registro de clientes y sus mascotas, agendar atenciones (como peluquería o veterinaria) y llevar el historial completo de servicios realizados.

## Autores

- **Sebastián Garay Núñez** — Ingeniería en Informática, Pontificia Universidad Católica de Valparaíso
- **Benjamín Lazcano** — Ingeniería en Informática, Pontificia Universidad Católica de Valparaíso
- **Vicente Olguín** — Ingeniería en Informática, Pontificia Universidad Católica de Valparaíso

## Funcionalidades principales

_(El sistema inicia con datos precargados para facilitar las pruebas)._

1. **Agregar cliente:** Registro de nombre, RUT (con validación para evitar duplicados), teléfono y dirección.
2. **Agregar mascota a cliente:** Búsqueda del dueño por RUT y registro de nombre, tipo, raza y edad de la mascota.
3. **Agregar servicio a mascota:** Búsqueda por RUT del cliente y nombre de la mascota para registrar el tipo de servicio, fecha, descripción, precio y estado.
4. **Listar clientes y mascotas:** Visualización jerárquica de todos los clientes, sus mascotas asociadas y su historial de servicios.

## Estructura del proyecto

- **Clases principales:** `Veterinaria`, `Cliente`, `Mascota`, `Servicio`.
- **Operaciones:** Gestión modular de altas (`Agregar`) y consultas (`Mostrar`) para clientes, mascotas y servicios.

## Tecnologías utilizadas

- **Java** (JDK)
- **NetBeans IDE**
- **GitHub**

## Requisitos

- **Java JDK** instalado (JDK 11 o superior recomendado).
- **NetBeans IDE** (recomendado) u otro IDE compatible con proyectos Java (IntelliJ IDEA, Eclipse o VS Code).

## Cómo compilar y ejecutar

1. Clona este repositorio en tu computador (o descárgalo como ZIP desde el botón **Code** de GitHub):

   ```bash
   git clone https://github.com/sebagarayn/INF2236_Programacion_Avanzada.git
   ```

2. Abre y ejecuta el proyecto:
   - **Opción A — Usando NetBeans IDE (Recomendada):**
     1. Abre **NetBeans IDE**.
     2. Ve a `File` -> `Open Project...` (o presiona `Ctrl + Shift + O`).
     3. Selecciona la carpeta **`Sistema de Gestión de Servicios de Cuidados de Mascotas`** dentro de `INF2236_Programacion_Avanzada`.
     4. Haz clic derecho sobre el proyecto y selecciona **`Clean and Build`** (o presiona `Shift + F11`).
     5. Ejecuta el proyecto con el botón **`Run Project`** (o presiona `F6`).

   - **Opción B — Usando otro IDE (IntelliJ IDEA / VS Code):**
     1. Abre la carpeta **`Sistema de Gestión de Servicios de Cuidados de Mascotas`** en tu IDE.
     2. Ubica la clase principal que contiene el método `main` dentro de `src/` y ejecútala directamente (ProyectoSIA.java).

## Fecha de desarrollo

- **Versión estable:** 29/08/2025
