# Configurar claves SSH para GitHub (Linux y Windows)

## Si pide usuario al hacer commit

Cuando clonas un repositorio **privado por HTTPS** (`https://github.com/...`), Git necesita credenciales en cada operación (`clone`, `pull`, `push`) y, si no las guarda en ningún sitio, te las vuelve a pedir.

Además, GitHub **ya no acepta la contraseña de la cuenta**. Para evitarlo hay que configurar una clabe SSH.

Para saber cómo está clonado tu repo, ejecuta `git remote -v` dentro de la carpeta:

- `https://github.com/usuario/repo.git` → HTTPS
- `git@github.com:usuario/repo.git` → SSH

---

## Parte 1: Crear la clave SSH

### En Linux
ytrsfg
1. Comprueba si ya tienes una clave:

   ```bash
   ls ~/.ssh
   ```

   Si ves `id_ed25519` y `id_ed25519.pub`, ya tienes una y puedes saltar al paso 3.

2. Genera una clave nueva:

   ```bash
   ssh-keygen -t ed25519 -C "correo@correo.com"
   ```

   Pulsa Enter para aceptar la ruta por defecto. Cuando pida una *passphrase*, es recomendable poner una. Si no quieres dale a enter.

3. *(Opcional, solo si pusiste passphrase)* Arranca el agente SSH y añade la clave, para que no te pida la passphrase en cada operación:

   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```

   Si no pusiste passphrase, sáltate este paso: SSH usa la clave por defecto (`~/.ssh/id_ed25519`) sin necesidad de agente. Además, muchos escritorios Linux (GNOME, KDE) ya arrancan un agente por su cuenta.

4. Copia la clave **pública**:

   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```

### En Windows

Puedes usar **PowerShell** o **Git Bash**. En Git Bash los comandos son idénticos a los de Linux, así que sigue la sección anterior. Estos son los pasos para PowerShell:

1. Comprueba si ya tienes una clave:

   ```powershell
   dir $env:USERPROFILE\.ssh
   ```

2. Genera una clave nueva:

   ```powershell
   ssh-keygen -t ed25519 -C "tu@correo.com"
   ```

   Pulsa Enter para aceptar la ruta por defecto (`C:\Users\TU_USUARIO\.ssh\id_ed25519`) y pon una *passphrase*.

3. *(Opcional, solo si pusiste passphrase)* Activa el agente SSH de Windows para que no te pida la passphrase en cada operación. Abre **PowerShell como administrador** y ejecuta:

   ```powershell
   Get-Service ssh-agent | Set-Service -StartupType Automatic
   Start-Service ssh-agent
   ```

   Después, en PowerShell normal, añade la clave al agente:

   ```powershell
   ssh-add $env:USERPROFILE\.ssh\id_ed25519
   ```

   Si no pusiste passphrase, sáltate este paso: SSH usa la clave por defecto sin necesidad de agente.

4. Copia la clave **pública** al portapapeles:

   ```powershell
   Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard
   ```

> **Importante:** copia siempre el archivo que termina en `.pub`. El otro archivo (`id_ed25519`, sin extensión) es tu clave **privada**: NO lo compartas o te minarán criptomonedas.

---

## Parte 2: Añadir la clave a GitHub

1. Entra en GitHub e inicia sesión.
2. Haz clic en tu foto de perfil → **Settings**.
3. En el menú lateral, entra en **SSH and GPG keys**.
4. Pulsa **New SSH key**.
5. Ponle un título que identifique el equipo (por ejemplo, "Portátil trabajo") y deja el tipo como **Authentication Key**.
6. Pega la clave pública en el campo **Key** y pulsa **Add SSH key**.

---

## Parte 3: Comprobar que funciona

Es igual en Linux y en Windows:

```bash
ssh -T git@github.com
```

La primera vez te preguntará si confías en el host (`Are you sure you want to continue connecting?`). Escribe `yes`.

Si todo va bien, verás un mensaje parecido a:

```
Hi tu-usuario! You've successfully authenticated, but GitHub does not provide shell access.
```

Ese mensaje es correcto: no es un error.

---

## Parte 4: Usar SSH en tus repositorios

### Clonar un repo nuevo por SSH

En la página del repo en GitHub, pulsa **Code** y elige la pestaña **SSH**. Copia la URL (tiene la forma `git@github.com:usuario/repo.git`) y ejecuta:

```bash
git clone git@github.com:usuario/repo.git
```

### Cambiar un repo que ya clonaste por HTTPS

Dentro de la carpeta del repo:

```bash
git remote set-url origin git@github.com:usuario/repo.git
git remote -v
```

A partir de ahí, `pull` y `push` ya no piden usuario.

---

## Resumen rápido

1. `ssh-keygen -t ed25519 -C "tu@correo.com"`
2. *(Opcional, solo con passphrase)* `ssh-add` para cargar la clave en el agente
3. Copiar la clave `.pub` y añadirla en GitHub → Settings → SSH and GPG keys
4. `ssh -T git@github.com` para comprobar
5. Clonar con `git@github.com:usuario/repo.git` o cambiar la URL con `git remote set-url origin ...`
