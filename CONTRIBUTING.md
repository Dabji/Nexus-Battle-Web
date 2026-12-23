# 🤝 Cómo contribuir / Contributing

---

# 🇪🇸 Español

Gracias por tu interés. **Nexus Battles VI** fue un proyecto académico de la UPB y su desarrollo principal terminó en octubre de 2026. Aun así, son bienvenidas las correcciones, las mejoras de documentación y las preguntas.

## Antes de empezar

- Los issues de los 15 repositorios se llevan en [Management](https://github.com/Dabji/Nexus-Battle-Management/issues). Para un error o una idea, abre uno allí e indica que es de `Nexus-Battle-Web`.
- Una vulnerabilidad **no** va en un issue: sigue la [política de seguridad](SECURITY.md).
- Al participar aceptas el [código de conducta](CODE_OF_CONDUCT.md).

## Flujo de trabajo

1. Haz un _fork_ y crea una rama desde `develop`.
2. Nombra la rama según el cambio: `feat/…`, `fix/…`, `docs/…`, `test/…` o `refactor/…`.
3. Escribe los commits con [Conventional Commits](https://www.conventionalcommits.org/es/): `fix(web): corregir …`.
4. Abre el Pull Request hacia `develop`, no hacia `main`.

## Comprueba tu cambio

```bash
npm ci
npm run lint
npm run format:check
npm run typecheck
npm run test:coverage
npm run build
```

La cobertura mínima es del **80 %**: por debajo, el comando falla.

## Reglas de arquitectura

- Las capas compartidas (`src/shared`, `src/lib`, `src/components`) **no importan de `src/features`**. Si el código es específico de una funcionalidad, pertenece a esa feature.
- Una feature **no importa de otra feature**. La comunicación ocurre por rutas, por estado compartido o por el cliente HTTP.
- Ninguna pantalla construye una URL de servicio a mano: todas las peticiones pasan por `src/lib/http.ts`.
- No se duplican reglas de negocio en la interfaz. Si el servicio ya filtra los productos publicados, la pantalla no vuelve a filtrarlos.
- No se simulan datos en una pantalla no implementada: se declara explícitamente su estado.

Las dos primeras se verifican en CI mediante reglas de ESLint. Un cambio que las incumpla no puede integrarse.

## Responsividad (RNF-07)

Toda interfaz nueva o modificada debe cumplir el contrato técnico definido en
[`docs/frontend/base-responsive.md`](docs/frontend/base-responsive.md), que es la fuente única de
verdad de las reglas responsive del repositorio.

La resolución mínima obligatoria de **referencia** para verificar `RNF-07` es `1360 × 768 px`. Esa
resolución no obliga por sí sola a introducir un breakpoint CSS (`sm:`, `md:`, `lg:`, `xl:`, `@media`
de ancho); un breakpoint solo se justifica ante una necesidad objetiva de layout.

Una interfaz nueva o modificada debe conservar, en esa referencia:

- contenido principal legible;
- navegación operable;
- acciones obligatorias accesibles;
- ausencia de superposición crítica;
- ausencia de overflow o recorte que impida completar el flujo.

Debe reutilizar los patrones y componentes compartidos existentes (`src/components/ui`, `AppLayout`)
en lugar de reimplementarlos de forma aislada, y no puede alterar una regla de negocio para lograr la
adaptación.

Todo Pull Request que afecte una interfaz debe registrar esta verificación en la plantilla del Pull
Request; uno sin impacto visual puede declarar "No aplica" con su justificación.

## Pruebas

- Pruebas de componente con Vitest y React Testing Library, consultando por rol y por texto accesible, no por clases CSS ni por estructura interna.
- Las peticiones se sustituyen en el límite de `fetch`, no en el del cliente HTTP: así la prueba ejercita también la construcción de la URL y el manejo de errores.
- Toda pantalla que consuma un servicio cubre los cuatro estados: cargando, error, vacío y contenido. El estado vacío y el error se verifican por separado, porque quien usa la aplicación necesita distinguirlos.
- No se admiten pruebas vacías, pruebas que solo afirman `true`, ni pruebas deshabilitadas sin justificación en el Pull Request.

## Qué esperamos de un Pull Request

- Un solo tema, con una descripción de **qué** cambia y **por qué**.
- Pruebas que fallarían sin tu cambio.
- Nada presentado como terminado si no lo está.
- Ni contraseñas, ni claves, ni tokens, ni datos personales.

---

---

# 🇺🇸 English

Thanks for your interest. **Nexus Battles VI** was an academic project at UPB and its main development ended in October 2026. Fixes, documentation improvements and questions are still welcome.

1. Issues for all 15 repositories live in [Management](https://github.com/Dabji/Nexus-Battle-Management/issues). Open one there first for bugs and ideas, and say it is about `Nexus-Battle-Web`. Report vulnerabilities through the [security policy](SECURITY.md) instead.
2. Fork the repository and branch from `develop`: `feat/…`, `fix/…`, `docs/…`.
3. Use [Conventional Commits](https://www.conventionalcommits.org/).
4. Run the checks listed above.
5. Open the pull request against `develop`. One topic per pull request, with tests that would fail without your change.

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Never include passwords, keys, tokens or personal data.
