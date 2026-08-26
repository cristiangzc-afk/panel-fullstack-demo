# Informe de verificación — Panel Full Stack Demo

## Resultado general

El proyecto fue corregido, ejecutado y comprobado localmente siguiendo la secuencia de la guía de laboratorio. La corrección principal fue declarar correctamente el botón `#btnVerificar` en `app.js`; sin esa declaración, el navegador producía un error de referencia y el botón no funcionaba.

## Comprobaciones realizadas

| Área | Comprobación | Resultado |
|---|---|---|
| Estructura | `index.html`, `styles.css`, `app.js`, `README.md` y `.gitignore` presentes | Correcto |
| JavaScript | `node --check app.js` | Correcto |
| Servidor local | `npx --yes http-server . -p 5500` | Correcto |
| Carga HTTP | `curl http://localhost:5500/` | Correcto |
| Interfaz | Título, tres tarjetas, versión y estado Backend visibles | Correcto |
| Interacción | Botón de verificación presionado en navegador | Correcto; mostró mensaje con hora |
| Git | Repositorio inicializado, identidad configurada y árbol limpio | Correcto |
| Historial | Commit inicial, actualización de versión, commit de branch y merge local | Correcto |
| Calidad | `git diff --check` en los cambios | Correcto |

## Historial local generado

```text
Integra cambios de la tarjeta Backend
Actualiza estado de la tarjeta Backend
Actualiza versión después de conectar GitHub
Crea proyecto web inicial
```

La rama principal es `main` y se creó la rama de colaboración `feature/cambia-tarjeta-backend`. La modificación integrada cambia el estado de **Backend Django** de **Preparado** a **En desarrollo** y mantiene la versión **v1.1 · Repositorio conectado a GitHub**.

## Bloqueo externo

La publicación remota no pudo completarse porque la cuenta de GitHub disponible en el entorno no tiene el permiso `createRepository`, y el acceso web quedó detenido en la página de inicio/recuperación de cuenta. Por seguridad no se inventaron credenciales ni se solicitó ninguna contraseña o código privado.

Para terminar las etapas remotas de la guía, después de recuperar el acceso se deben ejecutar desde la raíz del proyecto:

```bash
gh auth login
gh auth status
gh auth setup-git
gh repo create panel-fullstack-demo --public --source=. --remote=origin
git push -u origin main
git push -u origin feature/cambia-tarjeta-backend
gh pr create --base main --head feature/cambia-tarjeta-backend --title "Actualiza tarjeta Backend" --body "Cambia el estado visual de Backend a En desarrollo."
```

Después se debe hacer el merge de la Pull Request en GitHub y configurar **Settings > Pages > Deploy from a branch > main > /(root)**.

## Referencias

[1]: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site "GitHub Docs — Configuring a publishing source for GitHub Pages"
[2]: https://cli.github.com/manual/gh_auth_login "GitHub CLI manual — gh auth login"
[3]: https://cli.github.com/manual/gh_repo_create "GitHub CLI manual — gh repo create"
