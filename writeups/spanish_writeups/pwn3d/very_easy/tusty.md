# Machine: Tusty

**SO:** linux

**1.** La plataforma **pwn3d** ofrece máquinas por despliegue Docker o en formato para montarlo en Oracle VirtualBox o VMWare Workstation.  
En este caso se trata de una máquina **Linux** que se despliega con Docker, entonces, siguiendo los pasos que nos da la plataforma para el montaje, realizamos los siguientes comandos:

```bash
$ unzip tusty.zip
$ bash auto_run.sh tusty.tar
```

![tusty_1.png](../../../img/pwn3d/very_easy/tusty_1.png)

Con esto obtenemos la IP de la máquina objetivo: `172.17.0.2`, podemos anotarlo en algún lugar para no perderlo.

---

**2.** Ya teniendo la IP, podemos comenzar con la fase de reconocimiento. La herramienta básica y que usaremos en la gran mayoría de casos es [nmap](../../../../concepts/spanish_concepts/nmap.md).  
A esta herramienta le puedes agregar diferentes opciones para mejorar el reconocimiento; la combinación que uso en la mayoría de casos es:

```bash
$ nmap -p- --min-rate=5000 -sCV <IP>
```

Donde:

- `nmap`: herramienta a usar para el reconocimiento y mapeo de redes.  
- `-p-`: opción que nos permite analizar todos los puertos (65,535).  
- `--min-rate=5000`: establece la tasa mínima de paquetes que `nmap` enviará por segundo (aumenta la velocidad del escaneo)  

    > Advertencia: valores altos pueden provocar falsos positivos, activar IDS/IPS o perder paquetes en redes saturadas
- `-sCV`: combinación práctica que une dos cosas:
    - `-sC`: ejecuta los scripts NSE por defecto, útiles para detectar información común (vulnerabilidades simples, banners, etc.)
    - `-sV`: realiza detección de versiones de los servicios encontrados (intenta identificar software y versiones para cada puerto abierto).
- `IP`: dirección IP objetivo (en este caso `172.17.0.2`)

![tusty_2.png](../../../img/pwn3d/very_easy/tusty_2.png)

Encontramos dos servicios: `ssh` (puerto 22) y `http` (puerto 80).  
Para seguir con `ssh`, necesitamos credenciales para ingresar (usuario y contraseña), pero no tenemos ninguno de los dos, por eso comenzaremos con el servicio `http`.

---

**3.** Accediendo con un navegador a la dirección `http://172.17.0.2`, encontramos lo siguiente:

![tusty_3.png](../../../img/pwn3d/very_easy/tusty_3.png)

Explorando la páginca web, encontramos casi al final una "Tabla de Clasificación" con 3 nombres: *jane*, *tomcat* y *adolf*... talvez nos sirvan para después.

![tusty_4.png](../../../img/pwn3d/very_easy/tusty_4.png)

Siguiendo explorando la página, encontramos también una sección llamada "Contacto", donde podemos llenar los campos *Nombre*, *Correo Electrónico* y *Mensaje*.  
Podemos intentar aplicar [XSS](../../../../concepts/spanish_concepts/xss.md) en los campos para ejecutar JavaScript en el navegador, o también [SQLi](../../../../concepts/spanish_concepts/sqli.md) para inyectar comandos SQL y comprobar si la aplicación interactúa con una base de datos; sin embargo, en esta implementación la sección "Contacto" no procesa ni muestra el contenido, por lo que de momento no es explotable.

Por último, para finalizar la fase de exploración, podemos analizar el código fuente de la página.  
Podemos acceder a él usando la combinación `Ctrl+U` (o abriendo las herramientas de desarrollo con clic derecho y click en "Inspeccionar").

Al analizar el código fuente no se encontró nada destacable, así que hasta aquí termina nuestro análisis de la página.  
Lo único relevante que encontramos fue la lista de nombres. Dado que también tenemos acceso al servicio SSH, podríamos intentar un ataque de fuerza bruta contra dicho servicio usando esos nombres como usuarios posibles.

**Nota:** Los ataques por fuerza bruta deben realizarse únicamente en entornos autorizados y con fines educativos; no se deben usar contra sistemas en producción sin permiso explícito.

---

**4.** Para realizar el ataque de fuerza bruta, vamos a usar una de mis herramientas favoritas: [hydra](../../../../concepts/spanish_concepts/hydra.md), que nos permite probar rápidamente combinaciones de usuarios y contraseñas contra muchos protocolos (SSH, FTP, HTTP, SMTP, RDP, etc.)

En esta ocación, vamos a usar los nombres que encontramos en la página, para esto, vamos a crear un archivo cualquiera y agregar los 3 nombres encontrados, uno por cada linea.  
Para esto, uso el comando `nano` para crear el archivo (en caso que no exista) y entrar al modo de editación, para agregar los 3 nombres.

![tusty_5.png](../../../img/pwn3d/very_easy/tusty_5.png)

Ya teniendo nuestra wordlist de usuarios, vamos a aplicar el comando `hydra`, acompañado con algunas opciones obviamente:

```bash
$ hydra -L <wordlist_usuarios> -P <wordlist_contraseñas> ssh://<IP>
```

Donde:

- `hydra`: realiza ataques por diccionario/force-brute contra servicios de red.

- `-L <wordlist_usuarios>`: indica un archivo con una lista de usuarios (cada usuario en una línea). Hydra probará estos nombres como posibles cuentas.
    > También se puede usar `-l` en caso que queramos usar un único usuario en vez de una lista completa.
- `-P <wordlist_contraseñas>`: indica un archivo con una lista de contraseñas (cada contraseña en una línea). Hydra combinará estas contraseñas con los usuarios para probar autenticaciones.
    > También se puede usar `-p` en caso que queramos usar una única contraseña en vez de una lista completa.
- `ssh://<IP>`: especifica el servicio y el objetivo; en este caso SSH en la dirección `<IP>`. También se pueden añadir: `<puerto>` si el SSH no está en el 22 (ej. ssh://10.10.10.5:2222, si ssh está en el puerto 2222).

En la parte `<wordlist_usuarios>` pondremos el archivo que hemos creado donde están los nombres de los usuarios encontrados.

En la parte `<wordlist_contraseñas>` podemos poner una wordlist que contengan una buena lista de contraseñas, para este caso usé la wordlist: `/usr/share/metasploit-framework/data/wordlists/unix_passwords.txt`, que es una wordlist incluida con [Metasploit](../../../../concepts/spanish_concepts/metasploit.md) que contiene una colección de contraseñas comunes en sistemas Unix/Linux (passwords frecuentes, patrones y variantes)

![tusty_6.png](../../../img/pwn3d/very_easy/tusty_6.png)

¡Bingo! Obtuvimos las credenciales `user: jane` y `password: taylor`.  
Ahora podemos iniciar sesión en el servicio SHH.

---

**5.** Con las credenciales obtenidas, procederemos a acceder al servicio SSH.  
Usaremos el siguiente comando:

```bash
$ ssh <usuario>@<IP>
```

Donde:

- `ssh`: cliente/comando SSH para iniciar una sesión remota segura en otro equipo.

- `usuario`: el nombre de la cuenta en el sistema remoto (en este caso, `jane`)
- `IP`: la dirección del host objetivo (IP o nombre de dominio, en este caso `172.17.0.2`).

Nos pedirá la contraseña, por la cual escribiremos la contraseña encontrada (`taylor`):

![tusty_7.png](../../../img/pwn3d/very_easy/tusty_7.png)

Listo: ya estamos dentro de la máquina víctima.  
Ahora vamos a explorar qué hay en esta máquina. Primero veamos el contenido del directorio actual con `ls`.

Encontramos el archivo `user.txt` (muy típico en estas máquinas, donde suelen pedirse dos flags: `user.txt` y `root.txt`), por lo cual solamente nos falta la flag de root. ¡Vamos!

![tusty_8.png](../../../img/pwn3d/very_easy/tusty_8.png)

Un comando bastante recomendable para usar es:

```bash
$ sudo -l
```

Este comando muestra qué comandos podemos ejecutar con **sudo** (y si necesitas o no contraseña). Es útil para descubrir privilegios que el usuario tiene en la máquina y posibles vectores de escalada a root.

![tusty_9.png](../../../img/pwn3d/very_easy/tusty_9.png)

Observemos la última linea, `(ALL : ALL) NOPASSWD: /opt/whoami.sh`:

- `(ALL : ALL)`: el comando puede ejecutarse como cualquier usuario (incluyendo root) y desde cualquier host.
- `NOPASSWD`: no se pide contraseña al ejecutar ese comando con `sudo`.

- `/opt/whoami.sh`: es el comando concreto que `jane` puede ejecutar con `sudo`.

Podemos ejecutar el script `opt/whoami.sh` con `sudo`:

```bash
$ sudo /opt/whoami.sh
```

![tusty_10.png](../../../img/pwn3d/very_easy/tusty_10.png)

Esto simplemente imprime `root`, comprobando así que al ejecutar `/opt/whoami.sh` con `sudo`, el script se ejecuta como usuario `root`.

Usamos `cat` para mostrar el contenido del archivo.  
Este simplemente ejecuta el comando `whoami` (muestra el nombre del usuario efectivo con el que se está ejecutando la sesión o el comando).

Ahora probaremos si podemos modificar el archivo para poner otro comando como por ejemplo: `cat /root/root.txt` (que es la dirección típica donde se encuentra la flag de root en estas máquinas vulnerables, desde la raiz de la máquina).  
Entonces, ejecutando:

```bash
$ ls -l /opt/whoami.sh

-rwxrwxrwx 1 root root 23 Oct 26 01:06 /opt/whoami.sh
```

¿Qué significa esto?

- `-rwxrwxrwx`: permisos de lectura, escritura y ejecución para propietario, grupo y otros (modo 777).

- `root root`: propietario: root y grupo: root.
- `/opt/whoami.sh`: ruta del archivo.

Aunque el archivo es propiedad de `root`, cualquiera (incluido el usuario `jane`) puede modificarlo porque tiene permiso de escritura para “otros” (`w` en la tercera tripleta).

Entonces, vamos a modificarlo.  
Nuevamente usaré `nano` para editarlo:

![tusty_11.png](../../../img/pwn3d/very_easy/tusty_11.png)

Borré el comando `whoami` y puse `ls /root/`, para lista el contenido dentro del directorio `root/`.  
Ejecutándolo, obtenemos esto:

```bash
$ sudo /opt/whoami.sh

root.txt
```

Efectivamente, dentro del directorio `root/` tenemos el archivo `root.txt`, que debe contener la flag que nos falta.  
Ahora, para mostrar el contenido de `root.txt` simplemente cambiariamos nuevamente el comando que se tiene en `/opt/whoami.sh`:

![tusty_12.png](../../../img/pwn3d/very_easy/tusty_12.png)

¡Bingo! Obtuvimos las dos flags.  
Máquina resuelta.