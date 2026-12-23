<div align="center">

<img src="public/assets/logo.png" alt="The Nexus Battles VI" width="520" />

# Nexus Battles VI — Web

**THE NEXUS BATTLES VI: RETURN OF THE WARRIOR**

Un RPG de cartas y batallas por turnos en el navegador: elige un héroe, equípalo, combate en línea, subasta tu botín y compite en torneos.

<img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
<img src="https://img.shields.io/badge/TypeScript-7-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 7" />
<img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 8" />
<img src="https://img.shields.io/badge/Tailwind-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind 4" />
<img src="https://img.shields.io/badge/Vitest-300%20archivos%20de%20prueba-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest 300 archivos de prueba" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Recorrido por la tienda, el inventario, las misiones y la arena de Nexus Battles VI" width="800" />

[🎮 Qué es](#-qué-es) · [🎬 Tráiler](#-tráiler) · [📸 Galería](#-galería) · [🧱 Arquitectura](#-arquitectura) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [👥 Equipo](#-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎮 Qué es

**Nexus Battles VI** es un videojuego web hecho por 18 estudiantes de la Universidad Pontificia Bolivariana entre agosto y octubre de 2026, organizados en tres equipos Scrum. Son **12 servicios, una aplicación web y una infraestructura en AWS**, repartidos en 15 repositorios.

Este es el de la **aplicación web**: la única pieza que toca el jugador y la única que compartieron los tres equipos.

|                            |                                                                         |
| -------------------------- | ----------------------------------------------------------------------- |
| ⚔️ **Jugar Online**        | Salas 1v1, 2v2 y 3v3, chat en vivo y combate por turnos sobre WebSocket |
| 🤖 **Jugador vs Máquina**  | Batallas contra un rival controlado por IA                              |
| 🗺️ **Misiones**            | Tablón, dificultades, seguimiento animado e informe final               |
| 🏆 **Torneos**             | Inscripción por equipos y llaves de doble eliminación                   |
| 🎒 **Mi Inventario**       | Ocho héroes, armas, armaduras, ítems y épicas para equipar              |
| 🛒 **E-commerce**          | Carrito, lista de deseos y pago **simulado**                            |
| 🔨 **Subastas**            | Pujas, compra inmediata, puja automática y seguimiento                  |
| 🏛️ **Consola del Consejo** | Productos, misiones, roles, moderación, banners y chatbot               |
| 🌍 **Para todos**          | Español, inglés, francés y portugués · tema claro y oscuro              |

> [!NOTE]
> El juego estuvo publicado en AWS durante el curso. Las imágenes de esta página se grabaron con datos de prueba, y [puedes recorrer las pantallas en local](#-pruébalo-en-tu-equipo) sin montar ningún servicio.

## 🎬 Tráiler

En 90 segundos: cómo se juega, cómo se compra y todo lo que hay alrededor de la arena.

https://github.com/user-attachments/assets/696a922c-cac4-46fe-a0aa-368c54e82e1e

> El video en Full HD está en la [versión 1.0.0](https://github.com/Dabji/Nexus-Battle-Web/releases/tag/v1.0.0). El pago que aparece es simulado. Para recorrer las pantallas por tu cuenta, sigue [Pruébalo en tu equipo](#-pruébalo-en-tu-equipo).

## 📸 Galería

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/arena.webp" alt="Arena 3 vs 3" /><br /><sub>Arena 3 vs 3</sub></td>
<td align="center" width="50%"><img src="docs/media/tienda.webp" alt="E-commerce" /><br /><sub>E-commerce</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="docs/media/inventario.webp" alt="Mi Inventario" /><br /><sub>Mi Inventario</sub></td>
<td align="center" width="50%"><img src="docs/media/misiones.webp" alt="Tablón de misiones" /><br /><sub>Tablón de misiones</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="docs/media/subastas.webp" alt="Subastas activas" /><br /><sub>Subastas activas</sub></td>
<td align="center" width="50%"><img src="docs/media/torneo.webp" alt="Llaves del torneo" /><br /><sub>Llaves del torneo</sub></td>
</tr>
</table>

<details>
<summary><b>☀️ El mismo juego en tema claro</b></summary>

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/arena-claro.webp" alt="Arena" /><br /><sub>Arena</sub></td>
<td align="center" width="50%"><img src="docs/media/tienda-claro.webp" alt="E-commerce" /><br /><sub>E-commerce</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="docs/media/inventario-claro.webp" alt="Mi Inventario" /><br /><sub>Mi Inventario</sub></td>
<td align="center" width="50%"><img src="docs/media/misiones-claro.webp" alt="Misiones" /><br /><sub>Misiones</sub></td>
</tr>
</table>

</details>

<details>
<summary><b>🏛️ Cuenta y administración</b></summary>

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/inicio-sesion.webp" alt="Inicio de sesión" /><br /><sub>Inicio de sesión</sub></td>
<td align="center" width="50%"><img src="docs/media/cuenta.webp" alt="Mi cuenta" /><br /><sub>Mi cuenta</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="docs/media/estadisticas.webp" alt="Estadísticas y logros" /><br /><sub>Estadísticas y logros</sub></td>
<td align="center" width="50%"><img src="docs/media/moderacion.webp" alt="Cola de moderación" /><br /><sub>Cola de moderación</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="docs/media/notificaciones.webp" alt="Banners informativos" /><br /><sub>Banners informativos</sub></td>
</tr>
</table>

</details>

Cada repositorio de servicio tiene su propia demostración: la [batalla](https://github.com/Dabji/Nexus-Battle-Combat), la [compra](https://github.com/Dabji/Nexus-Battle-Commerce), las [subastas](https://github.com/Dabji/Nexus-Battle-Auction)…

## 🧱 Arquitectura

La aplicación **no sabe cuántos servicios hay detrás**. Pide todo al mismo origen, bajo `/api`, y es el proxy quien reparte.

```mermaid
flowchart LR
  subgraph navegador["🌐 Navegador"]
    direction TB
    rutas["routes + app<br/>armazón y guardas por rol"] --> features["features<br/>una por área del juego"]
    features --> shared["components · shared · lib<br/>interfaz, sesión, idiomas, HTTP"]
  end
  shared -->|"HTTPS /api"| caddy{{"Caddy<br/>proxy inverso"}}
  shared -->|"WebSocket"| caddy
  caddy --> juego["⚔️ Juego<br/>Combat · Missions · Tournament"]
  caddy --> economia["💰 Economía<br/>Catalog · Commerce · Auction · Wallet · Player-Inventory"]
  caddy --> personas["👤 Personas<br/>Account · Community · Notifications · Chatbot"]
```

Dos reglas las hace cumplir ESLint en cada PR, no la buena voluntad:

- Una **feature no importa de otra feature**.
- `shared`, `lib` y `components` **no pueden importar de `features`**.

<details>
<summary><b>📁 Estructura de carpetas</b></summary>

```text
src/
├── app/          Armazón, cabecera, guardas por rol y Consola del Consejo
├── routes/       Rutas del producto y vistas de desarrollo (/__dev)
├── features/     auction · battle-rooms · chat · commerce · missions · tournament …
├── components/   Piezas de interfaz reutilizables
├── shared/       Sesión, idiomas, sonido y biblioteca visual
├── lib/          Cliente HTTP y formato
└── test/         Configuración de pruebas
```

</details>

## 🧰 Tecnologías

| Pieza       | Elección                                   | Para qué                                                    |
| ----------- | ------------------------------------------ | ----------------------------------------------------------- |
| Interfaz    | React 19 · React Router 8 · Tailwind CSS 4 | Pantallas y estilos                                         |
| Datos       | TanStack Query 5 · Zustand 5               | Estado del servidor y del cliente, por separado             |
| Tiempo real | WebSocket nativo                           | Batallas y chat                                             |
| Idiomas     | i18next                                    | ES · EN · FR · PT; cada idioma se descarga solo si se elige |
| Sonido      | Howler + audio sintetizado por código      | Música y efectos sin muestras de terceros                   |
| Calidad     | TypeScript 7 · ESLint · Prettier · Vitest  | Tipos, reglas y pruebas, con cobertura mínima del 80 %      |
| Entrega     | Docker · Caddy · GitHub Actions            | Imagen estática que corre sin root                          |

## 🔧 Cómo se hizo

Tres sprints, una historia de usuario por rama y revisión obligatoria antes de integrar. El backlog completo está en [Management](https://github.com/Dabji/Nexus-Battle-Management) y las decisiones de arquitectura, en los [ADR](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

**Decisiones que marcaron el resultado**

- **Los tokens de acceso no tocan el disco.** Viven en memoria, y la sesión se recupera al recargar con una cookie `HttpOnly` que JavaScript no puede leer.
- **El navegador no decide nada importante.** Los roles solo dibujan la interfaz; cada servicio verifica la firma del token por su cuenta, y el daño de un golpe lo calcula Combat.
- **Cada pantalla se puede ver aislada.** Las rutas `/__dev` montan las vistas con datos de prueba. Un script revisa el paquete de producción y hace fallar la compilación si alguna se cuela.
- **Todo el arte animado se procesa con scripts.** 102 objetos y 8 héroes en pixel art, con origen y huella SHA-256 registrados.

**Problemas reales que nos enseñaron algo**

- **Dos ramas, dos verdades.** `main` y `develop` divergieron durante un sprint con trabajo en ambas; a la desplegada le faltaban 74 archivos, y cada mitad pasaba su CI en verde. Desde entonces `main` solo recibe la promoción completa de `develop`.
- **Pruebas verdes, producto roto.** Cuatro fallos del registro y del inicio de sesión solo aparecieron al usarlo con una persona delante. Dejamos de cerrar historias solo con la suite en verde.
- **Dos TypeScript a la vez.** El 7 compila, pero `typescript-eslint` aún no lo admitía, así que conviven el 7 y el 6 hasta que lo haga.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24** y npm 11.

```bash
git clone https://github.com/Dabji/Nexus-Battle-Web.git
cd Nexus-Battle-Web
npm ci
npm run dev
```

Sin ningún servicio levantado, estas vistas funcionan con datos de prueba:

| Vista                 | Dirección                                                          |
| --------------------- | ------------------------------------------------------------------ |
| Arena de batalla      | <http://localhost:5173/__dev/battle-rooms/battle-remaster-preview> |
| Lobby de Jugar Online | <http://localhost:5173/__dev/battle-rooms/lobby-remaster-preview>  |
| Mi Inventario         | <http://localhost:5173/__dev/inventory>                            |
| Misiones              | <http://localhost:5173/__dev/missions>                             |
| Tienda                | <http://localhost:5173/__dev/ecommerce/marketplace-preview>        |
| Subastas              | <http://localhost:5173/__dev/auction/marketplace>                  |
| Torneo                | <http://localhost:5173/__dev/tournament/registration>              |

Para jugar de verdad hacen falta los servicios: el arranque completo está en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure).

<details>
<summary><b>🧪 Comprobaciones, las mismas que corre el CI</b></summary>

```bash
npm run typecheck      # TypeScript 7
npm run lint           # reglas y límites entre features
npm run format:check
npm run test:coverage  # falla por debajo del 80 %
npm run build          # incluye la revisión del paquete de producción
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): sesión, variables, Docker y detalles de TypeScript
- [Idiomas](docs/frontend/i18n.md) · [Diseño adaptable](docs/frontend/base-responsive.md) · [Biblioteca visual](docs/visual-library/arquitectura-biblioteca-visual.md)
- [Origen y licencias de los recursos](docs/assets/README.md)
- [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | **Web** ← estás aquí                                                       | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Equipo

**Team Alfa**

<table><tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Scrum Master</sub></td>
<td align="center" width="140"><a href="https://github.com/Richard117297"><img src="https://github.com/Richard117297.png?size=120" width="64" alt="Richard117297" /><br /><sub><b>Richard117297</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/juanpa-arenas-upb"><img src="https://github.com/juanpa-arenas-upb.png?size=120" width="64" alt="juanpa-arenas-upb" /><br /><sub><b>juanpa-arenas-upb</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/Eraserheavy"><img src="https://github.com/Eraserheavy.png?size=120" width="64" alt="Eraserheavy" /><br /><sub><b>Eraserheavy</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/StonksUp"><img src="https://github.com/StonksUp.png?size=120" width="64" alt="StonksUp" /><br /><sub><b>StonksUp</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Product Owner</sub></td>
</tr></table>

**Team Beta**

<table><tr>
<td align="center" width="140"><a href="https://github.com/Lemoncreamyy"><img src="https://github.com/Lemoncreamyy.png?size=120" width="64" alt="Lemoncreamyy" /><br /><sub><b>Lemoncreamyy</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/jhostyn2024"><img src="https://github.com/jhostyn2024.png?size=120" width="64" alt="jhostyn2024" /><br /><sub><b>jhostyn2024</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Product Owner</sub></td>
<td align="center" width="140"><a href="https://github.com/Jalex-2"><img src="https://github.com/Jalex-2.png?size=120" width="64" alt="Jalex-2" /><br /><sub><b>Jalex-2</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/krypticslang"><img src="https://github.com/krypticslang.png?size=120" width="64" alt="krypticslang" /><br /><sub><b>krypticslang</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/MEDINAX-JUAN"><img src="https://github.com/MEDINAX-JUAN.png?size=120" width="64" alt="MEDINAX-JUAN" /><br /><sub><b>MEDINAX-JUAN</b></sub></a><br /><sub>Scrum Master</sub></td>
</tr></table>

**Team Gama**

<table><tr>
<td align="center" width="140"><a href="https://github.com/STICHWAR"><img src="https://github.com/STICHWAR.png?size=120" width="64" alt="STICHWAR" /><br /><sub><b>STICHWAR</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/Santiagovi2006"><img src="https://github.com/Santiagovi2006.png?size=120" width="64" alt="Santiagovi2006" /><br /><sub><b>Santiagovi2006</b></sub></a><br /><sub>Scrum Master</sub></td>
<td align="center" width="140"><a href="https://github.com/GabrielSastoque"><img src="https://github.com/GabrielSastoque.png?size=120" width="64" alt="GabrielSastoque" /><br /><sub><b>GabrielSastoque</b></sub></a><br /><sub>Product Owner</sub></td>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/xocamacho"><img src="https://github.com/xocamacho.png?size=120" width="64" alt="xocamacho" /><br /><sub><b>xocamacho</b></sub></a><br /><sub>Developer</sub></td>
<td align="center" width="140"><a href="https://github.com/oscarsantoya"><img src="https://github.com/oscarsantoya.png?size=120" width="64" alt="oscarsantoya" /><br /><sub><b>oscarsantoya</b></sub></a><br /><sub>Developer</sub></td>
</tr></table>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). El arte, el audio y la marca van aparte: su origen y condiciones están en el [inventario de recursos](docs/assets/inventario-activos.md). Proyecto académico de la Universidad Pontificia Bolivariana (UPB).

---

<div align="center">

## 🇺🇸 English

</div>

**Nexus Battles VI** is a browser-based card RPG with turn-based battles, built by 18 students at Universidad Pontificia Bolivariana, Colombia from August to October 2026. Three Scrum teams delivered **12 services, one web app and its AWS infrastructure** across 15 repositories. This one holds the **web app**.

- ⚔️ **Play online:** 1v1, 2v2 and 3v3 rooms, live chat and turn-based combat over WebSocket, against people or an AI opponent
- 🗺️ **Missions and tournaments:** animated missions and double-elimination brackets
- 🎒 **Collect and trade:** eight heroes, gear, a store with **simulated** payments and live auctions
- 🏛️ **Back office:** products, roles, moderation, banners and the in-house chatbot
- 🌍 **Four languages** and light and dark themes

**Engineering highlights**

- The app talks to a single origin; a reverse proxy routes to each service, so the frontend never learns the topology.
- Access tokens stay in memory, and an `HttpOnly` cookie restores the session on reload.
- The server is the authority: the browser only sends intentions, and Combat resolves every hit.
- ESLint enforces the boundaries between features, and a script fails the build if a development view reaches production.

**Run it:** `npm ci && npm run dev` with Node.js 24, then open any `/__dev` view [listed above](#-pruébalo-en-tu-equipo). They run on sample data, no backend needed.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | **Web** ← you are here                                                     | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Art, audio and branding are covered separately in the [asset inventory](docs/assets/inventario-activos.md). Academic project of the Universidad Pontificia Bolivariana (UPB).
