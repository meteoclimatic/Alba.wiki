<div>
<h2 style="color:#FF0000;">
<center>La última versión de Cumulus es la 1.9.4 Build 1099 y se lanzó en Noviembre de 2014</center><br>
<center>En la actualidad (Agosto 2026) es totalmente operativa para las estaciones soportadas</center>
</h2>
</div>
<br><br>

Cumulus es un sofware de captación y gestión de datos meteorológicos de distintas marcas y modelos de estaciones meteorológicas automáticas (EMA). Es muy sencillo e intuitivo, capaz de generar gráficos e informes configurables y subir datos a distintas Redes Meteorológicas y a web,s privadas vía FTP

***

<a href="https://github.com/user-attachments/assets/48a858cb-5faf-4989-8b3f-8ade53764ac1"><img width="250" alt="640px-Principal" src="https://github.com/user-attachments/assets/48a858cb-5faf-4989-8b3f-8ade53764ac1"></a><a href="https://github.com/user-attachments/assets/3caa8772-1c43-4d3d-a890-755c1d2963eb"><img width="250" alt="Config_Estacion" src="https://github.com/user-attachments/assets/3caa8772-1c43-4d3d-a890-755c1d2963eb"></a><a href="https://github.com/user-attachments/assets/0551dedc-568e-4abc-aac4-7a85dbd55019"><img width="250" alt="Conf_internet1" src="https://github.com/user-attachments/assets/0551dedc-568e-4abc-aac4-7a85dbd55019"></img></a>

***


## Información Técnica
* **Autor:** Steve Loft (Escocia )
* **Sitio Web:** https://cumulus.hosiene.co.uk/
* **Sistemas Operativos:** Comprobado su funcionamiento en Windows XP SP2 y 3, Vista, Windows7 y Windows 8.1 en sistemas de 32 y 64.
* **Estaciones Soportadas:**
  * Davis Vantage Pro y Pro2, y Vue
  * Oregon Scientific WM918, WMR-918, WMR-928, WMR-968, WMR88, WMR100, WMR200
  * Estaciones EasyWeather (MyDEL, Nevada, Watson, Fine Offset, WH1080, WH1081, W8681, PCE-FWS 20, etc)
  * La Crosse WS-2300 y otros modelos de la gama WS23xx.
* **Última versión:** V1.9.4 de 28 de noviembre de 2.014 (discontinuado) 

***

## Instalación

La instalación de Cumulus es algo sumamente sencillo, tan sólo tendremos cuidado de instalarlo directamente en la raíz de "C", o de cualquier otro disco que tengamos en el ordenador, pero evitaremos colocarlo dentro de "Archivos de Programa", según especifica su autor.
Al ser un sofware libre lo podremos descargar sin problemas desde la web del autor, los enlaces están al principio de la página y en la sección enlaces.

Una vez descargado, ejecutaremos el archivo CumulusSetup.exe e iremos aceptando las distintas pantallas que nos vayan saliendo.

Insistimos, no lo instales en Archivos de Programas y si es una actualización y tienes página Web, vigila la pantalla en la que te pide si instala los archivos de la Web, dado que si tienes archivos reformados, te los modificará.
<br><br>
<img width="400" alt="Cumulusinsta1" src="https://github.com/user-attachments/assets/2cc0aaba-eeb5-45dc-b19f-07cd9411ad6d" />
<img width="400" alt="Cumulusinsta2" src="https://github.com/user-attachments/assets/b061af94-afe8-46f2-a71f-41c9c12a95d3" />
<img width="400" alt="Cumulusinsta3" src="https://github.com/user-attachments/assets/355e130f-056b-4967-846a-7350d7adddb6" />
<img width="400" alt="Cumulusinsta4" src="https://github.com/user-attachments/assets/7370527f-2cab-4603-9255-8923122421a2" />

## Configuración general

Después de instalar el programa,  la primera vez que lo ejecutemos se abrirá la pantalla de configuración del programa, donde tendremos que indicar al menos, el modelo de estación que vamos a usar.
<br><br>
<a href="https://github.com/user-attachments/assets/72e215d1-a24c-46a7-aa6f-bfd1fd22c092"><img width="400" alt="Config_Estacion" src="https://github.com/user-attachments/assets/72e215d1-a24c-46a7-aa6f-bfd1fd22c092" /></a>
<br>


### Station Type
Aquí marcaremos el tipo de estación correspondiente. Cuidado con las Fine Offset, dado que tiene opción para las normales  y para las que incorporan sensores UVA y de Radiación 

### Settings
En esta sección marcaremos siempre "use data logger", esto es necesario para que después de un tiempo sin funcionar Cumulus, al reconectarse con las consolas, lea todos los datos desde la última vez que se apagó el programa.

El resto de opciones varía un poco entre los gustos personales y el tipo de estación que se utilice. 

No se debe marcar la opción "use bearing zero when calm" dado que al no detectar movimiento de la veleta siempre marcaría dirección Norte

### Program Settings
* **Confirm Shutdown** La marcaremos para evitar un cierre accidental de forma que nos pregunta si realmente queremos cerrar el programa.
* **Close on Suspend** Si marcamos esta opción el programa se cierra al entrar Windows en modo suspensión ( MUY IMPORTANTE, no se debe permitir que Windows entre en modo suspensión cuando se está ejecutando Cumulus ).
* **Stop 2nd instance** Al marcar esta casilla evitaremos que Cumulus se ejecute por duplicado.
* **Restart if unplugged** Se reiniciará Cumulus si este detecta que se ha perdido la conexión con la consola.
* **Restart if data stops** Se reiniciará Cumulus si detecta que no le llegan datos aunque no haya pérdida de comunicación con la consola.

### Location

Sección para colocar las coordenadas de la estación, sirve para poder calcular las horas de salida y puesta del sol y resto de datos tipo almanaque.

### Units

Quizá la sección más importante, escoger de forma precisa las unidades en las que queremos guardar los datos de nuestra estación, nos evitará en el futuro tener que modificar toda la base de datos.

### Annual Rainfall

Aquí podremos, si disponemos del dato, apuntar el total de lluvia anual registrado antes de empezar a usar Cumulus, y el año y mes de inicio de los registros.

### Davis Type

Exclusivo para estaciones Davis, marcaremos "Serial" tanto para los datalogger con clavija RS-232 como para los que tienen USB. En este último caso tendremos que emular el puerto de serie con el programa CP-210X incluido en el Cd de instalación de Weatherlink.

Marcaremos TCP/IP en el caso de que usemos un sistema IP de comunicación entre la consola y el PC.

### Davis TCP/IP Settings

Configuración de puerto y dirección IP para las consolas Davis que se comuniquen por IP.

### Serial Port

Se corresponderá con el número de puerto de serie, físico o emulado, a través del cual se realiza la comunicación con la consola.

### xAP Settings

Apartado para configurar la dirección para la  comunicación con ciertos sistemas de domótica

### Logs roll over at

Marcar la casilla que se corresponda con la hora de inicio del día meteorológico.

### Data log interval
Marcar la frecuencia con la que deseamos que se guarden los datos en los archivos mensuales. Lo ideal sería hacerlo cada 5 minutos.

### Forecast

Marcar si queremos que Cumulus haga una predicción del tiempo en base a los datos de la estación.

## Configuración conexión internet

<a href="https://github.com/user-attachments/assets/30690455-f27a-4e2e-9c82-4f3ea162b7b8"><img width="400" alt="Conf_internet1" src="https://github.com/user-attachments/assets/30690455-f27a-4e2e-9c82-4f3ea162b7b8" /></a>


Desde esta pantalla, podremos configurar el programa para subir datos a distintos sitios de internet.

### Web Site

* **Host Name** Aquí colocaremos el nombre de nuestro dominio, por ejemplo "midominio.es".

* **Directory** El nombre del directorio al que queremos subir los datos.

* **Usename** El nombre de usuario del servicio FTP.

* **Password** La contraseña de usuario del servicio FTP

* **Forum URL** Viene por defecto la dirección del sitio de Cumulus, puedes cambiarla por la que creas conveniente.


### Webcam URL
La dirección a la que subes las imágenes de tu webcam si la tienes

### Web graphs
Aquí puedes ajustar el tamaño con el que se presentan los gráficos que genera Cumulus.

### Web Settings
* **Auto Update** Necesario marcarlo para que Cumulus suba los datos de forma automática.

* **Use Active FTP Mode** Normalmente no hay que marcarlo dado que la mayoría de los sitios precisan de modo pasivo para subir los archivos.

* **Use FTP Rename** Renombra los archivos una vez subidos, por lo que para Meteoclimatic no es conveniente marcarlo.

* **Delete Befor Upload** Borra los archivos que hay en el servidor antes de subir los nuevos, no es necesario marcarlo.

* **UTF-8 Encode** Dependiendo de las plantillas que usemos para nuestras páginas Web será necesario marcarlo.

* **Interval** El tiempo en minutos entre dos envíos de archivos.

Las tres siguientes se refieren al archivo Realtime, el tiempo entre envíosy si subimos o no el Realtime.txt. 

El resto de las secciones de esta pantalla son para configurar la subida de datos a otras redes meteorológicas y a twiter, a grandes rasgos se necesita el usuario, la contraseña y/o el ID del sitio

## Configuración para subir por FTP

<a href="https://github.com/user-attachments/assets/46e7af18-16ba-412e-8afd-f4eb91dd5ffb"><img width="400" alt="Cumulusenvio" src="https://github.com/user-attachments/assets/46e7af18-16ba-412e-8afd-f4eb91dd5ffb" /></a>


En esta segunda pestaña de configuración para los envíos de internet, podremos definir hasta 10 archivos distintos, Cumulus puede gestionar hasta 100, pero el resto hay que hacerlo de otra manera más compleja que no viene al caso pues para meteoclimatic nos sobran con estos.


En la columna "Local filenames" tenemos que poner la dirección donde tenemos guardada la [[La-Plantilla-Meteoclimatic]] que  hemos descargado de Meteoclimatic. Como normalmente la tendremos en "C", la dirección que debiéramos poner ahí sería "C:\MeteoclimaticT.htm". Si la hemos guardado en cualquier otro sitio, pondremos la dirección correcta.


En la columna "Remote filenames" pondremos la dirección  de nuestro servidor, pero como en la pantalla anterior hemos puesto ya el nombre de dominio y el directorio, aquí tendremos que poner sólo el resto de la dirección.


Supongamos que la dirección completa fuera "midominio.es/miestación/meteoclimatic.htm", bien, en este caso sólo tendríamos que poner en la casilla correspondiente "miestación/meteoclimatic.htm" o en algunos casos simplemente el nombre del archivo "meteoclimatic.htm". También se ha observado que en algunos sitios, es necesario poner la barra antes del nombre del archivo, quedando así "/meteoclimatic.htm"


Para poder enviar el archivo, tendremos que tener marcadas las casillas "Process" y "FTP", el resto, las tendremos desmarcadas salvo que las usemos para otros envíos ajenos a Meteocliamtic.

La dirección completa **midominio.es/miestación/meteoclimatic.htm** será la que tengamos que poner en nuestro perfil de Meteoclimatic, pera que los robots puedan encontrarla, si esta dirección no está bien, no aparecerás en la lista de estaciones.

## Configuración para subir con Visual Star Meteoclimatic

<a href=""https://github.com/user-attachments/assets/1c065d1f-b55f-4c3e-be2e-ab7cb24330ad""><img width="400" height="730" alt="Cumulusvisual" src="https://github.com/user-attachments/assets/1c065d1f-b55f-4c3e-be2e-ab7cb24330ad" /></a>


Si no disponemos de espacio FTP para poder subir nuestros archivos, Meteoclimatic pone a nuestra disposición el programa [[Visual Star Meteoclimatic]], el cual se encargará de enviar nuestro archivo Meteoclimatic.htm directamente a los servidores de Meteocliamtic.

Para ello la configuración de Cumulus cambia ligeramente con respecto al envío por FTP, como podemos ver en la imagen, queda todo igual menos la columna "Remote Filenames", dadoq ue en vez de poner una dirección de un servidor, vamos a poner una dirección de nuestro propio equipo, en este caso yo he escogido poner el archivo generado en "C" por lo que la dirección queda de la siguiente manera "C:\Meteoclimatic.htm". 

Se sigue marcando la casilla "Process", pero no marcamos la de FTP, ya que si lo hacemos, nos estaría generando mensajes de error continuamente.

== [[FAQ CU| '''Preguntas frecuentes y FAQ de Cumulus''']]==
===He usado WeatherLink muchos años. ¿Puedo traspasar los datos a Cumulus?===
Si. Sigue las instrucciones de este enlace en el foro de Cumulus

'''[http://sandaysoft.com/forum/viewtopic.php?f=6&t=11349 http://sandaysoft.com/forum/viewtopic.php?f=6&t=11349]'''

Está en inglés. Si algún amable usuario tiene paciencia, lo puede traducir e incorporar a la wiki de Meteoclimatic.

<br>
<br>
-----------------------------

<br>
'''[[Programas de adquisición de datos|Volver a Programas de adquisición de datos]]'''

'''[[Página principal|Volver al Indice General]]'''
