
<img width="240" alt="541px-Website" src="https://github.com/user-attachments/assets/36ed0763-39c2-42c9-951c-122881d94b64" />
<img width="240" alt="599px-Wviewindex" src="https://github.com/user-attachments/assets/5710ed62-3cc6-4c00-84ca-b4e45b603bf4" />
<img width="240" alt="599px-Wviewconfig1" src="https://github.com/user-attachments/assets/f50535be-740c-4fc7-b4af-2dc04c71b1bf" />
<img width="240" alt="599px-Wviewconfig2" src="https://github.com/user-attachments/assets/cb0449e2-03e7-4e8d-9b4f-fe472bd35082" />


Wview dejó de desarrollarse hace muchos años. Su web cerró hace mucho tiempo encontrándose el dominio, en Agosto de 2026, a la venta.

Actualmente el único sitio donde encontrar documentación es en https://web.archive.org/web/20190808171433/http://www.wviewweather.com/ y en el grupo de discusión en Google Groups, aunque a fecha de Agosto de 2026, el último comentario era de 2023, su enlace es https://groups.google.com/g/wview

Se hace mención a este software dado que muchos usuarios de Meteoclimatic aún lo conservan.

* Sistemas operativos: Linux, BSD, Mac OS X
* Estaciones soportadas:
  * Davis: Vantage Pro2, Pro, Vue
  * Fine Offset: PCE FWS20. Watson W8681, WH1080, WH1081, Elecsa 6975/6976, Ambient Weather WS1080/WS1090 y muchas variantes más que se comercializan con diferentes marcas y modelos
  * Oregon Scientific: WMR-USB (WMR88/WMR88A/WMR100/WMR100N/WMR200/WMRS200), WMR918/WMR928NX/WMR968
  * La Crosse: WS-2300/WS-2305/WS-2310/WS-2315 y unas cuantas marcas más que comercializan la misma estación con diferentes apariencias
  * Honeywell: Hideki, TFA Nexus/Sinus, Ventus W831, Mebus, Irox, Honeywell, Cresta TE923, TE923W, TE821W, WXR810, DV928 y muchas variantes más que se comercializan con diferentes marcas y modelos
  * Vaisala: WXT510/520
  * Texas Weather Instruments: Todos los modelos
* Servicios meteorológicos soportados
  * Meteoclimatic: Si, con plantilla personalizada.
  * CWOP/APRS: Si
  * Weather Underground: Si
  * Weather4you: Si
  * Awekas: Si, con plantilla personalizada.
  * WOW: Si, con plantilla personalizada y envío por script

# Como mandar datos a Meteoclimatic con Wview

## Paso 1. Configurar la plantilla de Meteoclimatic
El primer paso será editar una plantilla para configurar nuestros datos de Meteoclimatic, así como incorporando las etiquetas y valores a incorporar.

El "template" o plantilla, suele estar alojado en el directorio /etc/wview/html

Lo llamaremos meteoclimatic.htx (htx le va a indicar a Wview que genere como salida un fichero llamado meteoclimatic.htm, si quisieramos llamar el fichero de salida como meteoclimatic.html, debemos llamar a la plantilla como meteoclimatic.htmx)

Editamos el fichero con vuestro editor de Linux favorito. Aquí tienes un ejemplo

**Meteoclimatic.htx**<br>
`*VER=DATA2 *COD= *SIG= *UPD=<!--stationDate--> <!--stationTimeNoSecs--> *TMP=<!--outsideTemp--> *WND=<!--windSpeed--> *AZI=<!--windDirection--> *BAR=<!--barometer--> *HUM=<!--outsideHumidity--> *SUN= *UVI= *DHTM=<!--hiOutsideTemp--> *DLTM=<!--lowOutsideTemp--> *DHHM=<!--hiHumidity--> *DLHM=<!--lowHumidity--> *DHBR=<!--hiBarometer--> *DLBR=<!--lowBarometer--> *DGST=<!--hiWindSpeed--> *DSUN= *DHUV= *DPCP=<!--dailyRain--> *WRUN= *MHTM=<!--hiMonthlyOutsideTemp--> *MLTM=<!--lowMonthlyOutsideTemp--> *MHHM=<!--hiMonthlyHumidity--> *MLHM=<!--lowMonthlyHumidity--> *MHBR=<!--hiMonthlyBarometer--> *MLBR=<!--lowMonthlyBarometer--> *MGST=<!--hiMonthlyWindSpeed--> *MSUN= *MHUV= *MPCP=<!--monthlyRain--> *YHTM=<!--hiYearlyOutsideTemp--> *YLTM=<!--lowYearlyOutsideTemp--> *YHHM=<!--hiYearlyHumidity--> *YLHM=<!--lowYearlyHumidity--> *YHBR=<!--hiYearlyBarometer--> *YLBR=<!--lowYearlyBarometer--> *YGST=<!--hiYearlyWindSpeed--> *YSUN= *YHUV= *YPCP=<!--totalRain--> *EOT*`

Como véis, la estructura es sencilla, empezando por los datos de la estación, seguidos de los datos de la última lectura de la consola, los máximos y mínimos del día, del mes y del año.

* COD= Tendréis que indicar vuestro código de estación en Meteoclimatic
* SIG= Aquí tenéis que poner la firma que os ha facilitado Meteoclimatic y que podréis localizar en el perfil de vuestra estación.
También podéis apreciar que hay etiquetas que no tienen valores. En este ejemplo son datos de radiación solar y ultravioleta, ya que solo son usadas por las estaciones más avanzadas.

## Paso 2. Editar el fichero html-templates.conf
Este fichero, por lo genaral está situado en /etc/wview y es el fichero que indica a Wview que plantillas o "templates" se van a ejecutar.

En el fichero, indicamos a Wview que plantillas queremos que ejecute.

Para nosotros, es importante que aparezca la plantilla "meteoclimatic.htx"

**Html-templates.conf**<br>
`# # html-templates-classic.conf - define the HTML template files to use for HTML # and generic generation # # Note: Template expansion is performed in the order the files are listed # in this file. Thus, files to be included in other templates should # be listed before the templates that include them. # File Format # # 1) lines beginning with '#' or <blank> are ignored # # Column Format # # 1) template file name (must be in /etc/wview/html) # ############################################################################### ### Standard Include Macros (should be generated first) ############################################################################### header.incx header-big.incx nav-buttons.incx readings.incx ############################################################################### ### RSS Feed XML Template ############################################################################### ### Standard Weather RSS feed template - file generated is wxrss.xml and can ### be added to any html template to add an RSS feed to that page wxrss.xtx ############################################################################### ### Home Page Templates ############################################################################### ### Standard Home Page template index.htx ### Day/Night Home Pages - if you want a different homepage template based on ### day or night, uncomment these and copy your templates to ### /etc/wview/html/index-day.htx and /etc/wview/html/index-night.htx ### respectively #index-day.htx #index-night.htx ############################################################################### ### Historical Data Templates ############################################################################### ### Standard (no extra sensors) Weather Data almanac.htx Current.htx Daily.htx Weekly.htx Monthly.htx Yearly.htx parameterlist.htx ############################################################################### ### Current Conditions (Table Only) Template ############################################################################### #Current_Conditions.htx ############################################################################### ### Plantilla para Meteoclimatic ############################################################################### meteoclimatic.htx ############################################################################### ### AWEKAS Data Submission Template ############################################################################### awekas_wl.htx`

Con ello, Wview generará la plantilla de Meteoclimatic y la situará en /var/lib/wview/img

## Paso 3-a. Configura y utiliza el script para envío automático a Meteoclimatic
Deberás utilizar el script preparado para Linux.

[Utilidad Linux para envío de datos a Meteoclimatic](https://wiki.meteoclimatic.net/wiki/Linux-PHP_Meteoclimatic)

<img width="640" align="right" alt="640px-Perfilmeteoclimatic" src="https://github.com/user-attachments/assets/60d17c43-1741-4aee-a50b-413d81b3230c" />

## Paso 3-b. Dile a Meteoclimatic donde buscar la plantilla

Como último paso, una vez que se estén generando las plantillas correctamente, tendremos que ponerlas a disposición del robot de Meteoclimatic.

En este momento, no es posible que Wview envíe los datos directamente a Meteoclimat, pero si que Meteoclimatic los busque en el servidor WEB que le indiquemos.

Para ello, en el perfil de nuestra estación indicaremos la URL donde vamos a dejar disponible dicha plantilla.



<img width="618" align="right" alt="618px-Routeropenoport" src="https://github.com/user-attachments/assets/42c6382c-f42a-4fda-9de6-b14e9d17c829" />
## Datos en nuestro propio servidor


Es la forma más sencilla.

Dado que al instalar Wview, ya se ha incluido un servidor WEB como Apache2, tan solo tendremos que abrir el puerto de nuestro router, por lo general el puerto 80.

Aquí tienes una imagen de como abrir el puerto 80, en el caso de un router para fibra óptica. Cada router es un mundo, por lo que la configuración será parecida, pero no igual.

Si no tenemos dirección IP estática en nuestro domicilio, que es lo más habitual, tendremos que hacernos con los servicios de un DNS dinámico o DDNS, tal como No-Ip o dyndns. Te hacemos la advertencia que aunque algunos de estos servicios es gratuito, cada vez van quedado menos.

<img width="635" align="right" alt="635px-Wviewftp1" src="https://github.com/user-attachments/assets/f9009a7a-3b2a-4a33-a091-1fddcaee5949" />
<img width="635" align="right" alt="635px-Wviewftp2" src="https://github.com/user-attachments/assets/13e59c63-618c-4b8a-ab4d-1aed5442fff1" />
## En servidor WEB externo



### ¿Que necesitamos?

Disponer de un servidor donde alojar nuestros datos.
Enviar los datos desde nuestro Wview hasta el servidor externo.

Afortunadamente, Wview tiene una opción para envío de ficheros, mediante FTP, a servidores externos.


Primero, en la configuración WEB de Wview, en la pestaña Services, activaremos la opción de FTP tal como se indica en el gráfico adjunto. Recuerda grabar los cambios.


Posteriormente en la misma configuración WEB de Wview, en la pestaña FTP tendremos que indicar los datos de nuestro servidor externo, su URL, nuestro usuario y password y la ubicación remota de los ficheros. Por último indicaremos que ficheros queremos enviar.

Solo nos queda grabar los cambios otra vez y reiniciar Wview.