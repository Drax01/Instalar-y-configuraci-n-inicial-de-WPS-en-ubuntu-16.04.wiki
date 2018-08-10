<p>Autor: Daniel Cardona Nogueira</p>
<p> </p>
<h1>1. Descarga</h1>
<p> Ingresamos a la url: http://wps-community.org/downloads</p>
<p>Antes de descargar debemos tener presente que versión de ubuntu (32bits/64bits) tenemos instalado en el computador, para esto hacemos clic en la barra de opciones del lado izquierdo en el icono de la tuerca:</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=163" alt="" width="338" height="1047" /></p>
<p>en la ventana que se abre hacemos clic en la parte inferior sobre el icono de la tuerca que se llama "Detalles"</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=164" alt="" width="108" height="99" /></p>
<p>ahora podemos ver que nuestro sistema operativo es de 64bits</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=162" alt="" width="638" height="361" /></p>
<p>ya sabiendo esto regresamos a la pagina de descarga WPS (http://wps-community.org/downloads) y descargamos la versión:</p>
<p>"wps-office_10.1.0.5672~a21_amd64.deb"</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=165" alt="" width="444" height="65" /></p>
<p>Normalmente por defecto las descargas del navegador (chrome, mozilla, navegador, safari, etc..) las guarda en el directorio de "Descargas" pero si no es así ya debe estar pendiente en que directorio lo guardo.</p>
<h1>2. Instalación</h1>
<p>Abrimos la terminal, esto se puede hacer presionando al mismo tiempo las teclas "Control+Alt+T" o también puede hacer clic en el botón DASH ubicado en la barra derecha, esquina superior, tecleamos terminal y clic en el icono "Terminal":</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=167" alt="" width="673" height="357" /></p>
<p>se abre la terminal, sabiendo la ubicación de nuestro paquete y su nombre (Directorio: Descargas y nombre del paquete: wps-office_10.1.0.5672~a21_amd64.deb) ingresamos los siguientes comandos:</p>
<p>cd /home/nombre de usuario/Descargas/ (Enter)<br />sudo dpkg -i wps-office_10.1.0.5672~a21_i386.deb (Enter)</p>
<p>o también se puede ejecutar con un solo comando que seria:</p>
<p>sudo dpkg -i /home/nombre de usuario/Descargas/wps-office_10.1.0.5672~a21_i386.deb (Enter)</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=168" alt="" width="680" height="127" /></p>
<p>en esta instalación nos registra un error que dice:</p>
<p>"Se encontraron errores al procesar: wps-office:i386"</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=169" alt="" width="685" height="122" /></p>
<p>Este error se debe que en algún momento de la instalación de ubuntu no se instalaron correctamente las dependencias o algo ocurrió en un momento dado y se encuentran dañadas, en pocas palabras el sistema tiene dependencias rotas y no las puede resolver para corregir esto se debe ejecutar el comando:</p>
<p>sudo apt-get install -f (Enter)</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=170" alt="" width="691" height="198" /></p>
<p>al reparar nuestras dependencias, volvemos a realizar la instalación del paquete:</p>
<p>sudo dpkg -i wps-office_10.1.0.5672~a21_i386.deb (Enter)</p>
<p>en este caso ya es exitoso:</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=171" alt="" width="694" height="227" /></p>
<p>ya podemos ejecutarlo:</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=172" alt="" width="692" height="440" /></p>
<h1>3. Cambio de idioma</h1>
<p>Por defecto WPS viene en ingles para cambiar el idioma, debe abrir la aplicación de wps como puede ser "W" (writer), en la esquina derecha superior encontramos un icono de forma de un libro con la letra "A", hacemos clic en el:</p>
<p> </p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=173" alt="" width="322" height="185" /></p>
<p>se abre una ventana donde seleccionaremos el idioma y clic en aceptar, la aplicación instalara el idioma:</p>
<p><img src="https://archivoprensa.cinep.org.co:12443/ti/front/document.send.php?docid=174" alt="" width="447" height="377" /></p>
<p>para que el idioma quede aplicado, se debe reiniciar el programa.</p>
<h1>4. Instalación de fuentes (tipo de letra) de windows en Ubuntu.</h1>
<p>Abrimos la terminal y ejecutamos el comando:</p>
<pre>sudo apt-get install ttf-mscorefonts-installer gsfonts-x11<br /><br />si deseamos fuentes extras ejecutamos el comando:<br /><br /></pre>
<pre>sudo apt-get install ttf-mscorefonts-installer gsfonts-other t1-xfree86-nonfree \
fonts-dustin fonts-f500 fonts-isabella fonts-larabie-deco fonts-larabie-straight \<br />fonts-larabie-uncommon fonts-ubuntu-title \
ttf-xfree86-nonfree xfonts-intl-european gsfonts-x11 \<br />gsfonts fonts-bpg-georgian ttf-sjfonts</pre>
<p>en cualquier caso después de ejecutar el o los comandos para que las aplicaciones como el paquete de office tome las fuentes, se debe finalizar con el comando:</p>
<pre>sudo fc-cache -f -v</pre>
<p>Nota: si después de ejecutar el comando:</p>
<pre>sudo fc-cache -f -v</pre>
<p>no se muestran las nuevas fuentes es posible que se deba reiniciar el computador.</p>
<p>NOTA: en la mayoría de los casos basta con solo utilizar el primer y tercer comando para instalar fuentes (tipo de letra).:</p>
<pre>sudo apt-get install ttf-mscorefonts-installer gsfonts-x11</pre>
<p><strong><code>sudo fc-cache -f -v</code></strong><br /><br /></p>
<h1>5. Corrector ortográfico en español</h1>
<p>Para instalar el corrector ortográfico en español, cierre wps, abra una terminal e ingrese los siguientes comandos:</p>
<pre>cd /opt/kingsoft/wps-office/office6/dicts<br /><br /></pre>
<pre>sudo wget http://wps-community.org/download/dicts/es_ES.zip<br /><br /></pre>
<pre>sudo unzip es_ES.zip<br /><br />ya puede abrir la aplicación y tendrá disponible el diccionario en español para la corrección <br />ortográfico.</pre>
