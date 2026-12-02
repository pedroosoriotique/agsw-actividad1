## Preparación del entorno

### ¿Cómo trabajan *VirtualBox* y *Vagrant*?

***VirtualBox*.** Actúa como el hipervisor (el motor que ejecuta y maneja el hardware virtualizado).
***Vagrant*.** Actúa como la herramienta de **IoC**. En lugar de instalar una ISO de de un sistema operativo e instalarla a través de una interfaz de instalación, se escribe un archivo de configuración de texto plano (```Vagrantfile```). ***Vagrant*** lee ese archivo, se conecta con ***VirtualBox*** y creará la máquina automáticamente mediante comandos.

### Instalación de *VirtualBox* y *Vagrant*

1. Descargue e instale las versiones para *Windows* de [***VirtualBox***](https://www.virtualbox.org/wiki/Downloads) y [***Vagrant***](https://developer.hashicorp.com/vagrant/install).

	![img01](assets/images/01-instalacion-ambiente-01.png)

	![img02](assets/images/01-instalacion-ambiente-02.png)

	**Nota:** Es posible que surjan errores al intentar iniciar una máquina virtual en ***VirtualBox*** si *Hyper-V* (la herramienta de virtualización nativa de *Windows*) se encuentra habilitado.  

	Si va a utilizar ***VirtualBox***, asegúrese de que *Hyper-V* no este activo. Puede desactivar esta función mediante el siguiente comando de *PowerShell* en *Windows 10*.  

	```powershell
	Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
	```

	En *Windows 11*, ejecute el siguiente comando en una terminal con privilegios elevados  

	```powershell
	bcdedit /set hypervisorlaunchtype off
	```

	También puede deshabilitar ***Hyper-V*** desde la configuración del sistema. Para ello presione las teclas *Windows* + R para abrir el cuadro de diálogo **Ejecutar**. Luego escriba *control* o *control.exe* y presione Enter. En el **Panel de control** siga las opciones Programas &rarr; Desinstalar un programa &rarr; Activar o desactivar las características de windows. Finalmente verifique que la casilla **Plataforma del hipervisor de Windows** se encuentre desmarcada.  

	![img03](assets/images/01-instalacion-ambiente-03.png)

	![img04](assets/images/01-instalacion-ambiente-04.png)

	Finalizada la instalación de ***VirtualBox*** y ***Vagrant*** es posible que se le pida reiniciar su computadora para que los cambios surtan efecto.  

	![img05](assets/images/01-instalacion-ambiente-06.png)

	Compruebe que la instalación se haya realizado correctamente ejecutando los comandos ```vagrant --help``` y ```vagrant --version``` en una nueva terminal.  

 	```powershell
	vagrant --help
	```

	```powershell
	vagrant --version
	```

	![img06](assets/images/01-instalacion-ambiente-07.png)

### Configuración e inicio de un nuevo entorno en *Vagrant*

1. Cree un nuevo directorio con el nombre sugerido en la actividad y luego acceda a él.

	```powershell
	New-Item -Path " .\server-unir-pedro.int" -ItemType Directory
	cd server-unir-pedro.int
	```

	![img07](assets/images/01-instalacion-ambiente-08.png)

	Tome nota de los siguientes comandos para creación, modificación y borrado de directorios desde *PowerShell*

	```powershell
	# Crear un directorio.
	New-Item -Path ".\NOMBRE_DIRECTORIO" - ItemType Directory
	```

	```powershell
	# Renombrar un directorio.
	Rename-Item -Path ".\NOMBRE_DIRECTORIO\" -NewName "NOMBRE_NUEVO_DIRECTORIO"
	```

	```powershell
	# Eliminar un directorio.
	Remove-Item -Path ".\NOMBRE_DIRECTORIO\" -Recurse -Force
	```

2. Inicialice un nuevo ambiente. ***Vagrant*** incorpora el comando ```vagrant init``` para inicialirzar un proyecto. El comando acepta un nombre y un URL como argumentos.

	Este comando descarga la imagen (*box*) especificada del **HCP Vagrant Registry** y genera un ```Vagrantfile``` en su directorio. El ```Vagrantfile``` describe el tipo de máquina y los recursos necesarios para la ejecución del proyecto, así como el software que debe instalarse y la forma en que se accede a él. Además, define el directorio raíz del proyecto; muchas de las opciones de configuración en ***Vagrant*** son relativas al directorio raíz.  

	Es recomendable incluir el ```Vagrantfile``` en el sistema de control de versiones; esto permitirá que todos los integrantes del proyecto se beneficien de ***Vagrant*** sin necesidad de realizar tareas de configuración previas.  

	Genere el archivo ```Vagrantfile``` ejecutando el comando ```vagrant init```  

	```powershell
	vagrant init debian/bookworm64
	```

	![img08](assets/images/01-instalacion-ambiente-09.png)

	![img09](assets/images/01-instalacion-ambiente-10.png)

	El archivo `Vagrantfile` generado contiene la siguiente configuración.

	```ruby
	Vagrant.configure("2") do |config|
		config.vm.box = "debian/bookworm64"
	end
	```

3. Modifique el archivo ```Vagrantfile``` para incluir configuraciones adicionales.

	```ruby
	Vagrant.configure("2") do |config|

		# El nombre del anfitrión.
		config.vm.hostname = "server-unir-pedro.int"

		# Configura la red en modo puente.
		# La configuración que se muestra abajo es importante para que el DNS, FTP y Samba funcionen correctamente.
		config.vm.network "public_network", ip: "192.168.1.200" use_dhcp_assigned_default_route: true

		config.vm.provider "virtualbox" do |vb|
			# El nombre de la máquina virtual.
			vb.name = "server-unir-pedro.int"

			# Configura la cantidad de memoria y de nucleos de procesamiento de la máquina virtual.
			vb.memory = "1536"
			vb.cpus = 1
		end

	end
	```

	Cada vez que ejecuta ```vagrant up``` o ```vagrant reload```, ***Vagrant*** reescribe automáticamente los archivos de configuración de red del sistema operativo para alinearlos con lo configurado en el archivo *Vagrantfile*. Por esta razón, cualquier cambio manual que hagas directamente en /etc/network/interfaces se borrará en el siguiente reinicio.  
	
	Para solucionar esto y habilitar el acceso SSH de forma permanente, debes hacer las configuraciones directamente en el archivo ```Vagrantfile``` de tu máquina anfitriona.  	

	Este parámetro es fundamental si quieres forzar a la máquina virtual a salir a internet directamente a través de tu router físico, ignorando por completo la red NAT de gestión de ***Vagrant***.  

	Es una solución limpia si experimenta alguno de estos problemas:  

	- **Problemas de DNS o proxy:** su máquina virtual no puede descargar paquetes (como ```apt update```) a través de la red NAT compartida de su host.
	- **Simulación de entornos reales:** Necesita que la máquina virtual se comporte exactamente como un servidor independiente en su red local, gestionando su propio tráfico externo de principio a fin.  
	
	El parámetro ```use_dhcp_assigned_default_route: true``` y la asignación de una ip estática cumplen funciones completamente distintas dentro de la configuración de red de ```Vagrant```.  

	
	- ```ip: "192.168.1.200"```: Esto le indica a ***Vagrant*** (y al hipervisor como VirtualBox) que configure la interfaz de red pública de la máquina virtual con una dirección IP estática específica. Esto te asegura que la máquina siempre será accesible en esa IP exacta dentro de tu red local.
	- ```use_dhcp_assigned_default_route: true:``` Esto maneja la ruta por defecto (*gateway*) para el tráfico de internet. Por defecto, cuando configuras una IP estática en una ```public_network```, ***Vagrant*** puede intentar establecer la ruta de salida a internet a través de ella o dejar la de la red NAT interna (la que ***Vagrant*** usa para el SSH). Al poner este parámetro en true, le está diciendo a la máquina virtual: "Aunque mi IP en esta red sea fija, quiero que mi puerta de enlace predeterminada para salir a internet la dicte el servidor DHCP de mi red local".

	### ¿Cuándo es útil esta combinación?

	Es una configuración muy común cuando necesitas que tu máquina virtual tenga una IP fija para que otros dispositivos de tu casa u oficina la encuentren siempre (por ejemplo, un servidor web de pruebas), pero dependes del router local (DHCP) para que le asigne correctamente los DNS y la puerta de enlace para poder navegar hacia internet sin tener que configurarlos a mano en el sistema operativo invitado.

	Si hace ajustes en el archivo```Vagrantfile``` use el comando ```vagrant reload``` para aplicar los cambios.  

	```powershell
	vagrant reload --provision
	```

4. Inicie la máquina virtual con el comando ```vagrant up```.

	```powershell
	vagrant up
	```

	![img10](assets/images/01-instalacion-ambiente-11.png)

	![img11](assets/images/01-instalacion-ambiente-12.png)

5. Una vez que el ambiente se esté ejecutando, ingrese a la máquina virtual a través de ```vagrant ssh```

	```powershell
	vagrant ssh
	```

	![img12](assets/images/01-instalacion-ambiente-13.png)

6. Obtenga información del sistema y de la interfaz de red.

	```bash
	lsb_release -irc && hostname && ip a
	```
	![img13](assets/images/01-instalacion-ambiente-14.png)

## Instalación de servicios Linux

### Instalación y configuración de SSH con *OpenSSH*

1. Actualice los repositorios e instale *OpenSSH*.

	```bash
	sudo apt update
	```

	![img14](assets/images/02-instalacion-ssh-01.png)

	```bash
	sudo apt install openssh-server -y
	```

	![img15](assets/images/02-instalacion-ssh-02.png)

2. Verifique que el servicio se esté ejecutando correctamente.

	```bash
	sudo systemctl status ssh
	```

	![img16](assets/images/02-instalacion-ssh-03.png)

	Debería ver un texto en verde que dice <code style="color: green;">active (running)</code>

3. Configure el acceso por contraseña. Por defecto las *cajas* de ***Vagrant*** solo permiten entrar con llaves seguras. Si desea conectarse desde cualquier terminal de *Windows* con usuario y contraseña, edite el archivo de configuración de SSH ```/etc/ssh/sshd_config```.

	```bash
	sudo vi /etc/ssh/sshd_config
	```

	Busque la línea ```PasswordAuthentication``` y verifique que el parámetro se encuentre descomentado y su valor este ajustado en ```yes```.

	```bash
	PasswordAuthentication yes
	```

	![img17](assets/images/02-instalacion-ssh-04.png)	

4. Reinicie el servicio SSH.

	```bash
	sudo systemctl restart ssh
	sudo systemctl status ssh
	```

	![img18](assets/images/02-instalacion-ssh-05.png)

	**VOLVER AQUÍ PARA COMPLETAR ESTE PASO DE LA INSTALACIÓN**. Por defecto, las cajas (*boxes*) de ***Vagrant*** están diseñadas para ser "inseguras" a propósito en entornos de desarrollo locales. Vienen configuradas para autenticarse exclusivamente mediante un par de claves criptográficas (llaves SSH privadas/públicas) que ***Vagrant*** gestiona automáticamente de forma interna.

	Aunque el usuario del sistema se llama **vagrant** y "conceptualmente" su contraseña por defecto es **vagrant**, ocurren dos cosas en los sistemas Linux modernos:  

	<ol style="list-style-type: lower-alpha;">
		<li><strong>La contraseña está bloqueada para inicios de sesión remotos.</strong> Muchas imágenes de <strong><em>Vagrant</em></strong> vienen con la cuenta explícitamente configurada para no aceptar su contraseña a través de SSH, obligando al uso de la llave pública.</li>
		<li><strong>Expiración o falta de hash.</strong> Al cambiar la contraseña manualmente en la máquina virtual (usando el comando <code>sudo passwd vagrant</code>), el sistema operativo Linux reescribe el hash de seguridad en el archivo /etc/shadow, activa formalmente la autenticación por contraseña para ese usuario y le permite al servidor SSH validar la credencial que introduces en tu terminal.</li>
	</ol>

	Cambie la contraseña del uuario **vagrant**.

	```bash
	sudo passwd vagrant
	```

	![img19](assets/images/02-instalacion-ssh-06.png)

	Valide la conexión por SSH desde otra terminal u otro programa de conexión SSH como *PuTTY*.

	![img20](assets/images/02-instalacion-ssh-07.png)

	![img21](assets/images/02-instalacion-ssh-08.png)


### Instalación y configuración del servidor DNS con *bind9*

1. Instale ***bind9*** y herramientas DNS. Instale el servidor DNS y un paquete de herramientas de diagnóstico (```dnsutils```).

	```bash
	sudo apt install bind9 bind9-utils dnsutils -y
	```

	![img22](assets/images/03-instalacion-dns-01.png)

	<!-- ```bash
	sudo hostnamectl set-hostname server-unir-pedro.int
	``` -->
2. Configure la zonas en ***bind9***. Se debe indicarle a ***bind9*** que nuestro servidor será la autoridad de la zona ```server-unir-tunombre.int``` (Zona Directa) y de su correspondiente resolución inversa.  

	Edita el archivo de configuración de zonas locales:  

	```bash
	sudo vi /etc/bind/named.conf.local
	```

	Pegue el siguiente bloque al final del archivo:

	```bash
	// Zona Directa
	zone "server-unir-pedro.int" {
		type master;
		file "/etc/bind/db.server-unir-pedro.int";
	};

	// Zona Inversa
	zone "1.168.192.in-addr.arpa" {
		type master;
		file "/etc/bind/db.192.168.1";
	};
	```
	![img23](assets/images/03-instalacion-dns-02.png)

3. Cree el archivo de **zona directa**. Cree el archivo de la zona directa copiando la plantilla por defecto.

	```bash
	sudo cp /etc/bind/db.local /etc/bind/db.server-unir-pedro.int
	sudo vi /etc/bind/db.server-unir-pedro.int
	```

	Reemplace el contenido del archivo por la siguiente estructura:

	```bash
	;
	; BIND data file for server-unir-pedro.int
	;
	$TTL    604800
	@       IN      SOA     server-unir-tunombre.int. root.server-unir-pedro.int. (
								 2         ; Serial
							604800         ; Refresh
							 86400         ; Retry
						   2419200         ; Expire
							604800 )       ; Negative Cache
	;
	@       IN      NS      server-unir-pedro.int.
	@       IN      A       192.168.1.200
	www     IN      A       192.168.1.200
	ftp     IN      A       192.168.1.200
	vpn     IN      A       192.168.1.200
	```

	![img24](assets/images/03-instalacion-dns-03.png)

4. Cree el archivo de **zona inversa**. Cree el archivo encargado de traducir la IP de vuelta al nombre de dominio.

	```bash
	sudo cp /etc/bind/db.127 /etc/bind/db.192.168.1
	sudo vi /etc/bind/db.192.168.1
	```

	Reemplace el contenido del archivo por el siguiente:

	```bash
	;
	; BIND reverse data file for 192.168.1.X
	;
	$TTL    604800
	@       IN      SOA     server-unir-pedro.int. root.server-unir-pedro.int. (
								  1         ; Serial
							 604800         ; Refresh
							  86400         ; Retry
							2419200         ; Expire
							 604800 )       ; Negative Cache
	;
	@       IN      NS      server-unir-pedro.int.
	200     IN      PTR     server-unir-pedro.int.
	```

	![img25](assets/images/03-instalacion-dns-04.png)

5. Valide la sintaxis y reinicie el servicio. ***bind9*** incorpora herramientas para validar que los archivos con la información de las zonas, no contengan errores tipográficos. Para validar errores ejecute estos comandos:

	```bash
	sudo named-checkconf
	sudo named-checkzone server-unir-pedro.int /etc/bind/db.server-unir-pedro.int
	```

	![img26](assets/images/03-instalacion-dns-05.png)

	Si la terminal no devuelve errores, es indicación que la configuración es estructuralmente correcta.

	```bash
	sudo systemctl restart bind9
	sudo systemctl enable named
	sudo systemctl status bind9
	```

	Tome nota que en distribucionas de Linux recientes, por motivos de seguridad y consistencia con el orden de arranque, ```systemctl```no realiza operaciones con los alias por lo que en lugar de usar el comando ```sudo systemctl enable bind9``` use ```sudo systemctl enable named```.

	![img27](assets/images/03-instalacion-dns-06.png)

6. Haga que ***Debian*** apunte a su propio servidor DNS. Para que su máquina empiece a resolver usando su propio BIND9, edite el archivo de resolución de nombres del sistema:

	```bash
	sudo vi /etc/resolv.conf
	```

	Modifique o agregue la línea ```nameserver``` para que apunte directamete a la IP de su servidor (o a ```127.0.0.1```).

	```bash
	domain server-unir-pedro.int
	search server-unir-pedro.int
	nameserver 127.0.0.1
	```

7. Para validar que su servidor DNS funcione, ejecute estos comandos en la terminal de ***Debian*** 

	- **Prueba de zona directa**

	```bash
	nslookup server-unir-pedro.int
	```

	Debería responder que el servidor ``` 127.0.0.1``` resolvió el dominio entregando la IP estática.
	![img28](assets/images/03-instalacion-dns-07.png)

	- **Prueba de zona inversa**

	```bash
	nslookup 192.168.1.200
	```

	Debería devolver el nombre de dominio ```server-unir-tunombre.int```.

	![img29](assets/images/03-instalacion-dns-08.png)

### Instalación y configuración del servidor *web* con *nginx*

1. Instale *nginx*.

	```bash
	sudo apt install nginx -y
	```

	![img30](assets/images/04-instalacion-servidor-web-01.png)

2. Verifique que el servicio esté corriendo.

	```bash
	sudo systemctl status nginx
	```
	
	![img31](assets/images/04-instalacion-servidor-web-02.png)

	Puede comprobar que hay respuesta del servidor *web* ingresando la dirección IP configurada para la máquina virtual en la barra de direcciones del navegador.

	![img32](assets/images/04-instalacion-servidor-web-03.png)

3. Cree un Virtual Host partiendo del nombre de dominio proporcionado en los lineamientos de la actividad.

	```bash
	sudo mkdir -p /var/www/server-unir-pedro.int/html
	sudo chown -R $USER:$USER /var/www/server-unir-pedro.int/html
	sudo chmod -R 755 /var/www/server-unir-pedro.int
	```

	![img33](assets/images/04-instalacion-servidor-web-04.png)

	Cree un archivo ```index.html``` sencillo para validar que el sitio responde:

	```bash
	vi /var/www/server-unir-pedro.int/html/index.html
	```

	![img34](assets/images/04-instalacion-servidor-web-05.png)

	```html
	<!DOCTYPE html>
	<html lang="es">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title>.:: ¡Hola mundo! ::.</title>
	</head>
	<body>
		<h1>¡Hola mundo!</h1>
	</body>
	</html>
	```

	![img35](assets/images/04-instalacion-servidor-web-06.png)

4. Crea el archivo de configuración para tu dominio en ```sites-available```:

	```bash
	sudo vi /etc/ngninx/sites/available/server-unir-pedro.int
	```

	![img36](assets/images/04-instalacion-servidor-web-07.png)

	Agrege la sigiente estructura:

	```bash
	server {
		listen 80;
		listen [::]:80;

		root /var/www/server-unir-pedro.int/html;
		index index.html index.htm;

		server_name server-unir-pedro.int www.server-unir-pedro.int;

		location / {
			try_files $uri $uri/ =404;
		}
	}
	```

	![img37](assets/images/04-instalacion-servidor-web-08.png)

5. Habilite el sitio creando un enlace simbólico hacia ```sites-enabled``` y desactive el sitio por defecto para evitar conflictos:

	```bash
	sudo ln -s /etc/nginx/sites-available/server-unir-pedro.int
	sudo rm -f /etc/nginx/sties-enabled/default
	```

	![img38](assets/images/04-instalacion-servidor-web-09.png)

6. Compruebe que la sintaxis de ```nginx``` no tenga errores y reinicie el servicio:

	```bash
	sudo ngninx -t
	sudo systemctl reload nginx
	sudo systemctl status nginx
	```

	![img39](assets/images/04-instalacion-servidor-web-10.png)

7. Realice las siguientes pruebas:

	Verifique encabezados y resolución de dominio:

	```bash
	sudo apt install curl -y
	```

	![img40](assets/images/04-instalacion-servidor-web-11.png)	

	```bash
	curl -I http://server-unir-pedro.int
	```

	![img41](assets/images/04-instalacion-servidor-web-12.png)

	Verifique el contenido HTML:

	```bash
	curl http://server-unir-pedro.int
	```

	![img42](assets/images/04-instalacion-servidor-web-13.png)

### Instalación y configuración del servidor *ftp* con *vsftpd*

1. Instale el paquete ```vsftpd```:

	```bash
	sudo apt install vsftpd -y
	```
	![img43](assets/images/05-instalacion-servidor-ftp-01.png)

	Haga una copia del archivo de configuración

	```bash
	sudo cp /etc/vsftpd.conf /etc/vsftpd.com
	```

	![img44](assets/images/05-instalacion-servidor-ftp-02.png)

2. Abra el archivo de configuración.

	```bash
	sudo vi /etc/vsftpd.conf
	```

	![img45](assets/images/05-instalacion-servidor-ftp-03.png)

	Asegúrese de que las siguientes directivas se encuentren descomentadas. Si no se encuentran en el archivo, agrégue los parámetros al final del archivo.

	```bash
	listen=NO
	listen_ipv6=YES
	anonymous_enable=NO
	local_enable=YES
	write_enable=YES
	local_umask=022
	dirmessage_enable=YES
	use_localtime=YES
	xferlog_enable=YES
	connect_from_port_20=YES
	chroot_local_user=YES
	allow_writeable_chroot=YES
	pasv_min_port=40000
	pasv_max_port=40100
	```

	![img46](assets/images/05-instalacion-servidor-ftp-04.png)
	
	**¿Qué es lo que hacen estos parémetros?** Desactiva el acceso anónimo, permite iniciar sesión a los usuarios locales del sistema, habilita la subida de archivos (```write_enable=YES```), enjaula a cada usuario en su propio directorio (```chroot_local_user=YES```) y define un rango de puertos pasivos limpio para evitar bloqueos de red.

3. Cree un usuario para la aplicación.

	```bash
	sudo adduser usuario-ftp
	```

	![img47](assets/images/05-instalacion-servidor-ftp-05.png)

4. Reinicie y verifique el servicio.

	```bash
	sudo systemctl restart vsftpd
	sudo systemctl status vsftpd
	```

	![img48](assets/images/05-instalacion-servidor-ftp-06.png)

5. Realice pruebas desde la terminal instalando el cliente ```ftp```.

	```bash
	sudo apt install ftp -y
	echo "Prueba de transferencia FTP" > prueba.txt
	ftp loclahost
	```

	![img49](assets/images/05-instalacion-servidor-ftp-07.png)

	Suba el archivo con el comando ```put``` y luego liste los archvios en el servidor con ```ls```. Finalice la sesión con el comando ```bye```.

	![img50](assets/images/05-instalacion-servidor-ftp-08.png)

	Una vez terminada la sesión de ```ftp``` puede verificar que el archivo haya quedado guardado en el servidor.

	```bash
	sudo ls -lh /home/usuario-ftp
	```
	
	![img51](assets/images/05-instalacion-servidor-ftp-09.png)

	También puede verificar directamente desde *Windows* usando *WinSCP* o *FileZilla*.

	![img52](assets/images/05-instalacion-servidor-ftp-10.png)

	![img53](assets/images/05-instalacion-servidor-ftp-11.png)

### Instalación de *Samba*

1. En la terminal ejecute el siguiente comando para iniciar la instalación de *Samba*.

	```bash
	sudo apt install samba -y
	```

	Haga una copia de seguridad del archivo de configuración.

	![img54](assets/images/06-instalacion-samba-01.png)

	```bash
	sudo cp /etc/samba/smb.cong /etc/samba/smb.conf.bak
	```

	![img55](assets/images/06-instalacion-samba-02.png)

2. Cree una carpeta para los recursos compartidos y asígnele permisos de lectura y escritura.

	```bash
	sudo mkdir -p /srv/samba/directorio-compartido
	sudo chmod -R 0775 /srv/samba/directorio-compartido
	sudo chown -R nobody:nogroup /srv/samba/directorio-compartido
	ls -lh /srv/samba
	```

	![img56](assets/images/06-instalacion-samba-03.png)

3. Configure el recurso compartido.

	```bash
	sudo vi /etc/samba/smb.conf
	```

	Vaya al final del arhcivo y agregue estos parmetros.

	```bash
	[server-unir-pedro]
		comment = Directorio compartido de prueba
		path = /srv/samba/directorio-compartido
		browseable = yes
		read only = no
		guest ok = no
		valid users = usuario-samba
		create mask = 0775
		directory mask = 0775
	```

	![img57](assets/images/06-instalacion-samba-04.png)

	![img58](assets/images/06-instalacion-samba-05.png)

4. Cree el usuario de *Samba* y dele permisos sobre la carpeta. Aun que *Samba* maneja su propia base de contrseñas, requiere que el usuario exista en el sistema.

	```bash
		sudo useradd -M -s /usr/sbin/nologin usuario-samba
		sudo smbpasswd -a usuario-samba
	```

	![img59](assets/images/06-instalacion-samba-06.png)

	Asigne la propiedad de la carpeta compartida a este usuario para que pueda crear y modificar archivos sin restricciones.

	```bash
	sudo chown -R usuario-samba:usuario-samba /srv/samba/directorio-compartido
	ls -lh /srv/samba
	```

	![img60](assets/images/06-instalacion-samba-07.png)

5. Verifique que no haya errores en ```smb.conf``` y reinicie el servicio de *Samba*.

	```bash
	testparm -s
	```
	![img61](assets/images/06-instalacion-samba-08.png)

	```bash
	sudo systemctl restart smbd
	sudo systemctl status smbd
	```

	![img62](assets/images/06-instalacion-samba-09.png)

6. Puede validar el funcionamiento de *Samba* dede la terminal instalando ```smbclient```.

	```bash
	sudo apt install smbclient -y
	```

	![img63](assets/images/06-instalacion-samba-10.png)

	```bash
	smbclient //localhost/server-unir-pedro -U usuario-samba
	```

	![img64](assets/images/06-instalacion-samba-11.png)

	También puede validar desde el equipo anfitrión.

	![img65](assets/images/06-instalacion-samba-12.png)

	![img66](assets/images/06-instalacion-samba-13.png)

	![img67](assets/images/06-instalacion-samba-14.png)

### Instalación de un servidor VPN con *WireGuard*

1. Wireguard hace partel del kernel de Debian. Asegúrese de tener instalada la última versión.

	```bash
	sudo apt install wireguard -y
	```

	![img68](assets/images/07-instalacion-wireguard-01.png)

2. Genere las claves del servidor y del cliente. Tenga presente que el acceso a cualquier directorio dentro de /etc/wireguard solo está permitido al usuario ```root```.

	```bash
	sudo mkdir -p /etc/wireguard/keys
	sudo -i
	cd /etc/wireguard/keys
	sudo umask 077
	```

	![img69](assets/images/07-instalacion-wireguard-02.png)

	Generar la clave del servidor y del cliente

	```bash
	wg genkey | sudo tee server_private-key | wg pubkey | sudo tee server_public.key
	wg genkey | sudo tee client_private.key | wg pubkey | sudo tee client_public.key
	```

	![img70](assets/images/07-instalacion-wireguard-03.png)

	Muestre las claves generadas para tenerlas a mano

	```bash
	sudo head -n 1 /etc/wireguard/keys/*.key
	```

	![img71](assets/images/07-instalacion-wireguard-04.png)

3. Cree el archivo de configuración para el servidor *WireGuard* (```wg0.conf```).

	```bash
	cd ..
	vi /etc/wireguard/wg0.conf
	```

	![img72](assets/images/07-instalacion-wireguard-05.png)

	Pegue el siguiente bloque:

	```bash
	[Interface]
	Address = 10.10.0.1/24
	ListenPort = 51820
	# Clave privada del servidor
	PrivateKey = OPWxXc9/DvJafLKfv5W5XtbiGP/pJTlzD0EZlYjRRVQ=

	PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE
	PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth1 -j MASQUERADE

	[Peer]
	# Clave pública del cliente
	PublicKey = wixCqtfGma8CQQuWoQfwj1J1Uyqr5nwQxkFhQBQnOgE=
	AllowedIPs = 10.10.0.2/32
	```

	![img73](assets/images/07-instalacion-wireguard-06.png)

4. Habilite el reenvío de paquetes. Para que el servidor pueda enrutar tráfico VPN correctamente, active el reenvío IPv4. Use ```exit``` para salir del usuario ```root``` y regresar al usuario ```vagrant```.

	```bash
	exit
	```

	![img74](assets/images/07-instalacion-wireguard-07.png)

	```bash
	echo "net.ipv4.ip_fordward=1" | sudo tee -a /etc/sysctl.conf
	sudo sysctl -p
	```

	![img75](assets/images/07-instalacion-wireguard-08.png)

5. Inice y ahblite el servicio VPN. Levante la interfaz ```wg0```y configúrela para que arranque con el sistema.

	```bash
	sudo systemctl enable wg-quick@wg0
	sudo systemctl start wg-quick@wg0
	sudo systemctl status wg-quic@wg0
	```

	![img76](assets/images/07-instalacion-wireguard-09.png)

6. Verifique la interfaz y el puerto activo en el servidor.

	```bash
	sudo wg show
	ip a show wg0
	```

	![img77](assets/images/07-instalacion-wireguard-10.png)

	También puede comprobar la conexión desde el equipo anfitrión instalando la aplicación oficial de *WireGuard* y luego cree un tunel vacío a partir de la siguiente configuración.

	```ini
	[Interface]
	# Clave privada cliente
	PrivateKey = WH3yxuWnB73xVjhBMdWqqt1vI/c5S2s+CnYShM2vEVc=
	Address = 10.10.0.2/24

	[Peer]
	# Clave pública servidor
	PublicKey = ZRHQkgEXlMPRxkNUkUvTiXQs9nJ+hRT9hWM1gSTy4nU=
	Endpoint = 192.168.1.200:51820
	AllowedIPs = 10.10.0.0/24
	PersistentKeepalive = 25
	```
	![img78](assets/images/07-instalacion-wireguard-11.png)

	![img79](assets/images/07-instalacion-wireguard-12.png)

	![img80](assets/images/07-instalacion-wireguard-13.png)

	Realice un ping a la dirección ```10.10.0.1``` y luego vuelva a mostrar la interfaz de la vpn desde la máquina virtual para validar que el *handshake* haya resultado exitoso.

	![img81](assets/images/07-instalacion-wireguard-14.png)

	![img82](assets/images/07-instalacion-wireguard-15.png)