# Git101
Yo no lo descargo porque ya lo tengo
Pues ahora va a dar conflicto
## Flujo básico
 
**clonar → rama → cambio → commit → push → pull**
 
```bash
git clone <url>
git switch -c mi-rama   # o: git checkout -b mi-rama
# ...haz tus cambios...
git add .
git commit -m "Describe qué cambiaste y por qué"
git push -u origin mi-rama
```
 
## Configuración inicial (una sola vez)
 
| Comando | Qué hace |
|---|---|
| `git config --global user.name "Tu Nombre"` | Define tu nombre para los commits |
| `git config --global user.email "tu@correo.com"` | Define tu correo para los commits |
 
## Empezar
 
| Comando | Qué hace |
|---|---|
| `git clone <url>` | Descarga un repositorio de GitHub |
| `git init` | Convierte la carpeta actual en un repositorio |
| `git remote -v` | Muestra a qué repositorio remoto está conectado |
 
## Ver qué pasa
 
| Comando | Qué hace |
|---|---|
| `git status` | Muestra archivos modificados y preparados |
| `git diff` | Muestra los cambios línea a línea |
| `git log --oneline` | Historial de commits resumido |
 
## Guardar cambios
 
| Comando | Qué hace |
|---|---|
| `git add <archivo>` | Prepara un archivo para el commit |
| `git add .` | Prepara todos los cambios |
| `git commit -m "mensaje"` | Guarda los cambios con un mensaje descriptivo |
 
## Sincronizar con GitHub
 
| Comando | Qué hace |
|---|---|
| `git pull` | Trae y aplica los cambios del remoto |
| `git fetch` | Trae los cambios sin aplicarlos |
| `git push` | Sube tus commits a GitHub |
| `git push -u origin <rama>` | Sube una rama nueva por primera vez |
 
## Ramas
 
| Comando | Qué hace |
|---|---|
| `git branch` | Lista las ramas |
| `git switch <rama>` | Cambia de rama |
| `git checkout <rama>` | Cambia de rama (forma clásica, equivale a `switch`) |
| `git switch -c <rama>` | Crea una rama y cambia a ella |
| `git checkout -b <rama>` | Crea una rama y cambia a ella (forma clásica, equivale a `switch -c`) |
| `git merge <rama>` | Une una rama con la actual |
 
## Deshacer
 
| Comando | Qué hace |
|---|---|
| `git restore <archivo>` | Descarta los cambios sin commit de un archivo |
| `git restore --staged <archivo>` | Quita un archivo de los preparados |
| `git revert <commit>` | Crea un commit que deshace otro (seguro en ramas compartidas) |
| `git stash` | Guarda cambios temporalmente sin hacer commit |
| `git stash pop` | Recupera los cambios guardados |
| `git reset --soft HEAD~1` | Deshace el último commit conservando los cambios |
 
### Deshacer un commit que todavía no has subido (sin push)
 
| Quiero... | Comando |
|---|---|
| Deshacer el último commit y **conservar** los cambios preparados | `git reset --soft HEAD~1` |
| Deshacer el último commit y **conservar** los cambios sin preparar | `git reset HEAD~1` |
| Deshacer el último commit y **descartar** los cambios (¡no se puede recuperar!) | `git reset --hard HEAD~1` |
| Cambiar el mensaje del último commit | `git commit --amend -m "nuevo mensaje"` |
| Añadir al último commit un archivo que se me olvidó | `git add <archivo>` y después `git commit --amend --no-edit` |
 
**Sacar un archivo o un cambio de un commit** (el último, sin push):
 
```bash
git reset --soft HEAD~1          # deshace el commit, los cambios quedan preparados
git restore --staged <archivo>   # quita de los preparados lo que no quieres en el commit
git commit -m "mensaje"          # vuelve a hacer el commit solo con lo que sí quieres
```
 
Para deshacer varios commits, cambia `HEAD~1` por `HEAD~2`, `HEAD~3`, etc.
 
> **Si ya has hecho push:** no uses `reset` en ramas compartidas, porque reescribe el historial. Usa `git revert <commit>`, que crea un commit nuevo que deshace el anterior sin alterar lo ya publicado.
 
## Extras
 
| Comando | Qué hace |
|---|---|
| `git tag v1.0` | Marca un commit con una versión |
| `.gitignore` | Archivo donde se listan los archivos que Git debe ignorar |
 
## Buenas prácticas
 
- Haz `git pull` antes de empezar a trabajar.
- No trabajes directamente en `main`: crea una rama.
- Escribe mensajes de commit que digan qué y por qué.
- Nunca subas contraseñas, claves ni archivos temporales.