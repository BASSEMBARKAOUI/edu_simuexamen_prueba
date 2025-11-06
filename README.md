# Examen práctico

## Objeto

El objeto de este ejercicio es realizar una evaluación práctica de lo tratado durante el curso.

Dispones en este equipo de:

- **Sistema operativo Ubuntu**
- [VS Code](https://code.visualstudio.com)
- [Google Chrome](https://www.google.com/intl/es/chrome/browser-tools/)
- [Git](https://git-scm.com)
- [Docker](https://docs.docker.com/desktop/)
- [GnuPG `v2.2.27`](https://gnupg.org)
- [Virtual Box](https://www.virtualbox.org/)
- [GNS3](https://www.gns3.com/)
- [Vagrant](https://developer.hashicorp.com/vagrant/docs)

**Nota importante. Si te bloqueas y no sabes resolverlo. NO preguntas durante la prueba. Recuerda que es un examen, que tus dudas las podremos resolver en su revisión.**

## Preparación del entorno

## Pasos

1. Genera tu par de claves pública/privada para ssh con el siguiente comando:

    ```bash
    # Generarás tu par de claves
    ssh-keygen -t rsa -q -f "$HOME/.ssh/id_rsa" -N ""

    # Imprimirás por consola tu clava pública para copy/pastearla en gitlab
    cat ~/.ssh/id_rsa.pub
    ```

    ![Captura setting ssh keys en Gitlab](./doc/img/captura-gitlab-sshkeys.png)

1. Realiza un FORK de este repositorio. **No cambies ni el `Project name` ni el `Project slug` solo selecciona *namespace* tu usuario** (como ya has hecho en las actividades prácticas).

1. Da acceso de `DEVELOPER` al profesor tal y como ya has hecho otras veces en las actividades prácticas.

1. Clona tu repositorio (tu fork) en la siguiente ubicación `~/git/`

    ```bash
    mkdir ~/git
    cd ~/git
    git clone <url-tu-fork>
    cd edu-sad-examen-2406-14-jun
    ```

1. Configura git con tus datos en el ordenador del aula:

    ```bash
    git config --global user.name "Nombre Apellido1 Apellido2"
    git config --global user.email "...@iessanclemente.net"
    ```

1. Crea y sitúate en tu *release branch*. Recuerda, esta es la forma de hacerlo. Pon el nombre de tu rama de entrega tal y como lo has hecho en tus actividades prácticas.

    ```bash
    git checkout -b rb/examen/nombreApellido/develop
    ```

1. Sincroniza antes de continuar con tu repo en gitlab con los siguientes comandos (no te olvides de la flag `-u` en el push para que las rama local y remota queden *trackeadas*):

    ```bash
    git commit --allow-empty -m "Listo para sincronizar"
    git push -u origin rb/examen/nombreApellido/develop
    ```

1. Resuelve el/los ejercicios según las [especificaciones](Especificaciones.md). Podrás ir sincronizando tus commits según avances en su realización. Realiza cuando lo consideres conveniente un `add`, un `commit` y un `push` (puedes hacer todos los commits que quieras, eso ya lo sabes).

    ```bash
    git add .
    git commit -m "Mi mensaje explicativo del commit"
    git push
    ```

1. Cuando hayas terminado, copia el checksum de tu último commit (el que corresponde con la versión final de la entrega). Te lo dará el comando `git log -1 --oneline` y escríbelo donde se te indique durante la prueba.

   ```bash
   git log -1 --oneline

   d864725 (HEAD -> rb/examen/nombreApellido/develop) Mi entrega final
   ___^___
   # Este checksum es lo que debes indicar donde se te indique
   ```

## Snapshot del repo

```bash
% tree -L 4
```
