# 🔒 Política de seguridad / Security Policy

---

# 🇪🇸 Español

## Versiones

| Versión              | Estado                                    |
| -------------------- | ----------------------------------------- |
| `main`               | Recibe correcciones, según disponibilidad |
| Versiones anteriores | Sin soporte                               |

**Web** es parte de un proyecto académico terminado. No hay un tiempo de respuesta garantizado.

## Reportar una vulnerabilidad

**No abras un issue público.** Usa el [reporte privado de GitHub](https://github.com/Dabji/Nexus-Battle-Web/security/advisories/new) e incluye:

- Qué parte está afectada y en qué commit.
- Los pasos para reproducirlo.
- El impacto que tendría.

No adjuntes contraseñas, tokens ni datos de otras personas.

## Particularidades de este repositorio

- **Todo lo que se envía al navegador es público.** Cualquier variable con prefijo `VITE_` acaba en el paquete servido al cliente. En este repositorio no se declara ningún secreto, clave de API ni credencial, y no debe declararse.
- **La sesión vive en memoria.** El testimonio de acceso no se guarda en `localStorage`; en el almacenamiento del navegador solo quedan preferencias y datos temporales de navegación.
- Las reglas de negocio no se duplican en la interfaz. Una comprobación en el cliente es una ayuda para quien usa la aplicación, nunca un control de seguridad: el servicio debe rechazar igualmente la petición.
- El cliente HTTP es la única puerta de salida. Concentrar las peticiones evita que una pantalla construya una URL a mano y termine hablando con un origen inesperado.
- La imagen de producción sirve estáticos con Caddy y **no incluye runtime de Node**, lo que reduce la superficie de ataque. Se envían las cabeceras `X-Content-Type-Options`, `Referrer-Policy` y `X-Frame-Options`.

## Identidad y secretos

- La configuración sensible llega por variables de entorno. `.env` está ignorado por Git y los archivos de ejemplo no contienen valores reales.
- Ninguna evidencia, registro o captura debe incluir contraseñas ni tokens.

---

---

# 🇺🇸 English

Only `main` receives fixes, on a best-effort basis: this is a finished academic project.

**Please do not open a public issue for a vulnerability.** Use GitHub's [private report](https://github.com/Dabji/Nexus-Battle-Web/security/advisories/new) with the affected component and commit, the steps to reproduce it and its impact. Do not attach passwords, tokens or other people's data.
