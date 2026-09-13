# Panel Full Stack Demo

Proyecto web estático utilizado en el laboratorio de Desarrollo Full Stack para practicar:

- trabajo local en Visual Studio Code;
- control de versiones con Git;
- repositorios remotos en GitHub;
- ramas y commits;
- colaboración mediante Pull Request;
- publicación con GitHub Pages.

## Archivos principales

- `index.html`: estructura semántica principal de la página.
- `styles.css`: presentación visual y diseño responsivo.
- `app.js`: interacción y validación visual del botón.
- `.gitignore`: exclusiones básicas para el repositorio.

## Requisitos

No se requiere `npm install` ni ninguna dependencia externa. Basta con un navegador web moderno. Para probarlo con un servidor local se puede usar Node.js, Python o la extensión Live Server de Visual Studio Code.

## Ejecución local

Con Node.js disponible:

```bash
npx --yes http-server . -p 5500
```

Con Python disponible:

```bash
python3 -m http.server 5500
```

Luego abrir `http://localhost:5500` y pulsar **Verificar interacción**. El mensaje debe confirmar que JavaScript está activo y mostrar la hora local.

## Flujo Git de la entrega

Desde la carpeta raíz del proyecto:

```bash
git init
git branch -M main
git status

git add index.html README.md .gitignore
git commit -m "feat: crear estructura base del proyecto"

git add styles.css
git commit -m "feat: aplicar estilos visuales"

git add app.js
git commit -m "feat: implementar interacciones y validaciones de la interfaz"
```

Antes de cada commit se debe comprobar `git status` y solo se debe ejecutar `git commit` cuando existan cambios preparados. El historial se puede revisar con:

```bash
git log --oneline --decorate --graph --all -n 10
```

## GitHub y etiqueta de versión

Después de crear un repositorio vacío en GitHub, configurar el remoto y subir la rama principal:

```bash
git remote add origin https://github.com/USUARIO/NOMBRE_REPO.git
git remote -v
git push -u origin main

git tag -a v1.0 -m "Entrega final EPE1"
git push origin v1.0
```

Si `origin` ya existe, no se debe agregar nuevamente; basta con verificarlo mediante `git remote -v`. La etiqueta `v1.0` identifica la entrega final.

## Publicación en GitHub Pages

1. Abrir el repositorio en GitHub.
2. Entrar en **Settings → Pages**.
3. En **Source**, seleccionar **Deploy from a branch**.
4. Seleccionar la rama `main` y la carpeta `/(root)`.
5. Pulsar **Save** y esperar la generación del enlace público.

La URL de GitHub Pages muestra la aplicación publicada y es distinta de la URL del repositorio, que muestra el código fuente y el historial.

## Verificación final

La entrega está lista cuando se cumple todo lo siguiente:

```bash
git status
git log --oneline --decorate --graph --all -n 10
git tag --list
git remote -v
```

El estado esperado es un árbol de trabajo limpio, tres commits visibles, la etiqueta `v1.0` y un remoto `origin` configurado.
