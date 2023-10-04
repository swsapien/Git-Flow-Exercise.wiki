## Git-Flow

![gitflow](https://alb3rtoalonsocom.files.wordpress.com/2020/08/devops_0.jpg)
### Lineamientos
* Las subidas a producción siempre se realizan desde Master.
* Master siempre debe ser estable y encontrarse listo para desplegarse.
* El trabajo siempre se realiza sobre Develop. Poniendo el foco en que el producto sea liberable y disponible.
* La rama de Release viene a ser utilizada para estabilizar el desarrollo.
* Cuando desarrollamos una característica, esta se realiza sobre una rama Feature.
* Los miembros del equipo pueden trabajar conjuntamente sobre esa rama Feature.
* Las ramas Feature siempre hacen merge con Develop.
* Las ramas Feature siempre se eliminan después del merge con Develop.
* Las ramas HotFix siempre se eliminan después del merge con master y Develop.
* Existe una rama llamada Hotfix para resolver problemas críticos de producción. Además, esta nueva rama será fusionada con Master y Dev tan pronto se solucione dicho inconveniente.


## Git
GIT es un sistema de control de versiones distribuido ampliamente utilizado que permite a los desarrolladores rastrear cambios en el código fuente de un proyecto a lo largo del tiempo. Facilita la colaboración entre equipos de desarrollo, el seguimiento de revisiones y la gestión de ramas de desarrollo, lo que hace que sea más fácil trabajar en proyectos de software de manera eficiente y coordinada.

### Comandos básicos de Git.

* `git init`: Inicia un nuevo repositorio Git en un directorio.
* `git clone [URL]`: Clona un repositorio Git existente desde una URL remota a tu sistema local.
* `git add [archivo]`: Agrega un archivo al área de preparación (staging area) para ser incluido en el próximo commit.
* `git commit -m "[mensaje]"`: Crea un nuevo commit con los cambios en el área de preparación y agrega un mensaje descriptivo.
* `git status`: Muestra el estado actual de tu repositorio, incluyendo archivos modificados, agregados y sin seguimiento.
* `git log`: Muestra un registro de los commits en la rama actual, incluyendo información sobre el autor y la fecha.
* `git branch`: Muestra una lista de ramas en el repositorio y resalta la rama actual.
* `git checkout [nombre-rama]`: Cambia a una rama diferente en tu repositorio.
* `git pull`: Obtiene los cambios más recientes desde una rama remota y los fusiona con tu rama actual.
* `git push`: Envía los commits locales a una rama remota.

### Configurar llave SSH de la cuenta de GitHub.
#### Windows

Instalar ssh-agent
`Get-Service ssh-agent | Set-Service -StartupType Automatic -PassThru | Start-Service`

Verifica que esté ejecutando.
`start-ssh-agent.cmd`

Generar ssh-key
`ssh-keygen -t ed25519 -C "your_email@example.com"`

Agregar clave a ssh-agent
`ssh-add` 
`ssh-add ~/.ssh/id_ed25519`

Abrir el archivo .pub y agregarlo a la cuenta de github.
settings -> SSH keys -> New SSH key

`ssh-ed25519 AAAAC3Nz............................ your_email@example.com`

#### Mac

Generar ssh-key
`ssh-keygen -t ed25519 -C "your_email@example.com"`

Verificar que esté ejecutando el ssh-agent
`eval "$(ssh-agent -s)"`

Crear archivo de configuración.
`touch ~/.ssh/config`

Abrir el archivo config
`open ~/.ssh/config`

Agregar el siguiente contenido al archivo
```bash
Host github.com
  HostName github.com
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

Agregar clave ssh al ssh-agent
`ssh-add --apple-use-keychain ~/.ssh/id_ed25519`

Abrir el archivo .pub y agregarlo a la cuenta de github.
settings -> SSH keys -> New SSH key

`ssh-ed25519 AAAAC3Nz............................ your_email@example.com`

## Git-Flow
Los siguientes comandos son usados para llevar el flujo de git-flow.

Se requiere instalar [gitflow](https://github.com/nvie/gitflow).
```bash
git clone repositorio
git flow init 
git flow feature start "name"
git flow feature finish "name"
git flow feature publish "name"
git flow hotfix start "name"
git flow release start "name"
```
Más comandos de gitflow
```bash
git flow feature [list] [-v]
git flow feature start [-F] <name> [<base>]
git flow feature finish [-rFk] <name|nameprefix>
git flow feature publish <name>
git flow feature track <name>
git flow feature diff [<name|nameprefix>]
git flow feature rebase [-i] [<name|nameprefix>]
git flow feature checkout [<name|nameprefix>]
git flow feature pull <remote> [<name>]
```
