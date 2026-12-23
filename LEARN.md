# 🎓 Aprende con Web / Learn with Web

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Web** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo hacer que doce servicios se sientan como un solo juego?

## Paso 1: Ordenar por funciones, no por tipos

Cada parte del juego vive en su carpeta dentro de `src/features` y no puede importar de otra. Lo compartido sube a un lugar común.

> **Aprendizaje clave:** los límites entre carpetas son los límites entre equipos.

## Paso 2: Tratar al servidor como la verdad

La pantalla envía intenciones y dibuja respuestas. Nunca decide si un golpe acertó.

> **Aprendizaje clave:** el cliente puede mentir; el servidor no debe creerle.

## Paso 3: Diseñar los estados que nadie fotografía

Cargando, vacío, sin conexión y error son pantallas también. En un juego en vivo aparecen todos los días.

> **Aprendizaje clave:** un producto se juzga por cómo falla, no solo por cómo funciona.

## 🧪 Ejercicios

1. Arranca el proyecto y abre las vistas de demostración que indica el README.
2. Añade una frase a los cuatro idiomas y compruébala cambiando el selector.
3. Reduce la ventana a 1360 × 768 y busca algo que se superponga.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Web** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you make twelve services feel like a single game?

## Step 1: Organize by feature, not by file type

Each part of the game lives in its own folder under `src/features` and cannot import from another. Shared pieces move up.

> **Key takeaway:** folder boundaries are team boundaries.

## Step 2: Treat the server as the truth

The screen sends intentions and draws answers. It never decides whether a hit landed.

> **Key takeaway:** the client can lie; the server must not believe it.

## Step 3: Design the states nobody screenshots

Loading, empty, offline and error are screens too. In a live game they show up every day.

> **Key takeaway:** a product is judged by how it fails, not only by how it works.

## 🧪 Exercises

1. Start the project and open the demo views listed in the README.
2. Add a sentence in all four languages and check it with the language switcher.
3. Resize the window to 1360 × 768 and look for anything that overlaps.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
