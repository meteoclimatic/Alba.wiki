## WeatherLink, aunque siga funcionando en ordenadores con sistema operativo Windows 10 y Windows 11, es un software muy obsoleto y no se actualiza desde hace muchos años (última versión 6.0.5 de Diciembre de 2018)
<br>
<img width="393" height="393" alt="Wl1" src="https://github.com/user-attachments/assets/38171bae-bbd0-4f8e-ba91-b15be724ff2c" />
<img width="393" height="393" alt="Wl3" src="https://github.com/user-attachments/assets/a6b2767f-3128-4dc7-b115-44b78d503b28" />
<br><br>
**WeatherLink** es un software exclusivo para las estaciones **Davis Instruments**. Tiene un interfaz gráfico muy conseguido, siendo muy fácil ver todas las variables meteorológicas y la generación de gráficos e informes.

Es facil de  configurar y muy estable.

Este software es gratuito, aunque para su funcionamiento es imprescindible un Datalogger de Davis Instruments

## Información técnica
* **Autor:** Davis Instrument
* **Sitio web:** http://www.weatherlink.com
* **Sistemas operativos:** Windows (NT, 2000, ME, XP, Vista, Win7, Win8), Mac OS X
* **Estaciones soportadas:** Vantage Pro2, Pro, Vue, Weather Monitor II, Wizard III, Perception II

## Como descargar Weatherlink (Agosto 2026)
* Davis ha modificado en varias ocasiones el procedimiento para descargar Weatherlink
* Actualmente (Agosto de 2026) debes haberte registrado en Weatherlink.com aunque sea con la cuenta gratuita.
* Para descargar nos situamos en la información de la cuenta (en la derecha de la pantalla) y hacemos click en el icono que representa a una persona y posteriormente elegiremos la opción **Computer Software"

<a href="https://github.com/user-attachments/assets/21dc667b-ec75-411f-9dc1-3c92d29be563"><img width="400" alt="weatherlink" src="https://github.com/user-attachments/assets/21dc667b-ec75-411f-9dc1-3c92d29be563" /></a>

## ¿Qué es Weatherlink?

Se trata de un software utilizado por las estaciones de la marca Davis Instruments
Su cometido principal está dirigido a almacenar en ficheros mensuales, los valores registrados por la estación, en nuestro ordenador.
El camino que recorren los datos es: 

`estación >> datalogger >> consola >> ordenador`

Los ficheros, mensuales, generados por Weatherlink, tienen un formato binario, es decir, no están pensados para ser entendibles por humanos. El nombre que reciben estos archivos es: "aaaa-mm.wlk"; por ejemplo, Diciembre de 2015 sería: "2015-12.wlk".

La consecuencia de tener un formato binario, es que no podemos editarlos con los medios tradicionales.

En los archivos *.wlk reside la información de un mes, en el intervalo de tiempo que hayamos establecido al ajustar el software (un buen ajuste sería el de 5 minutos).

Weatherlink tiene capacidad para realizar y automatizar FTP. Gracias a ello, podemos subir a nuestra web todo tipo de archivos generados por el programa (texto, gráficos, datos a Wunderground a PWS ..etc).

### Pros de Weathelink
* Muy fiable y robusto (es capaz de ejecutar varios procesos al mismo tiempo sin generar errores o bloqueos).

### Contras de Weatherlink
* No le gusta que otros programas externos conecten con el datalogger o "lean" los archivos wlk cuando están en uso. Para poder soslayar este inconveniente existen programas que "virtualizan los puertos COM del Pc.
* Gráficos austeros.
* No crea una base de datos SQL

## Configurar WeatherLink para Meteoclimatic

Antetodo, guarda la plantilla llamada "meteoclimatic.htx" que te has tenido que  descargar previamente desde Meteoclimatic en la carpeta "Sample Templates" de Weatherlink.

En el menú superior del WL pulsa sobre "Setup" y selecciona "Internet Settings". 

<img width="649" height="470" alt="001wl" src="https://github.com/user-attachments/assets/f4a23b31-9d9a-4d6e-87d5-04c246f7f29a" />

* En la opción "Internet transfer enabled" pulsa el botón a su derecha para activarlo y dejarlo en "On"* 
* Pulsa sobre "Internet Connection Settings". Selecciona las opciones:
  * Connect through a local server
  * Use passive mode
  * Internet Transfer Enabled
* Configura los datos de tu servidor FTP para ejecutar las transferencias de datos a Internet. Para ello debes tener a mano los datos de tu proveedor.
* En "Host" debes introducir el nombre del servidor FTP de tu proveedor.
* Bajo "Username" y "Password" debes indicar el nombre de usuario y contraseña, respectivamente, para acceder a tu servidor FTP.
* Indica en "Remote path" el directorio del servidor en el que se publican los archivos visibles para la web --según el servidor puede ser "/" o "/httpdocs" u otros; consulta la documentación de tu servidor. Escribe la ruta sin las comillas.

<img width="650" height="487" alt="002wl" src="https://github.com/user-attachments/assets/3ef7457f-4e7b-4248-b945-da6b95fbbdf1" />

Después de pulsar sobre "OK" cerrará la ventana y regresará a la ventana principal de configuración donde podrás observar los cambios hechos anteriormente (color rojo).

Pulsa sobre "Configure" en "Profile 1". Si tuviéramos más estaciones para un mismo WL habría que configurar "Profile 1" y "Profile 2".

<img width="650" height="487" alt="003wl" src="https://github.com/user-attachments/assets/936c363f-03f2-4fc1-9540-f2839f65d30c" />

Una vez hecho clic sobre "Configure" se abrirá otra ventana de configuración dividida en 4 casillas. Marca la opción "Download Weather Station First" y luego pulsa sobre el botón "Select Template Files".

<img width="650" height="487" alt="004wl" src="https://github.com/user-attachments/assets/2775be72-6ceb-4a0e-946d-c39ea197c6ff" />

Pulsa sobre "Add" en la nueva ventana. Busca la plantilla "meteoclimatic.htx" que has guardado al principio en la carpeta "Sample Templates". 

<img width="646" height="468" alt="005wl" src="https://github.com/user-attachments/assets/f61f9a4f-928a-4a16-abf5-8fb603e1bdb4" />

La plantilla seleccionada anteriormente deberá aparecer en la lista según se muestra. Si es así, pulsa sobre "Ok". 

<img width="650" height="470" alt="006wl" src="https://github.com/user-attachments/assets/179a31da-6275-4053-9108-58502f2f62bf" />

Un vez finalizado el paso anterior presentará de nuevo esta ventana donde deberás configurar el tiempo de envío de datos a Internet. 

Una vez finalizado, pulsa sobre los botones "Ok" de las ventanas que quedan abiertas. La configuración de WL ha finalizado.

Recuerda volver a la configuración de tu estación en Meteoclimatic y rellenar el campo "URL de la plantilla" con la dirección completa en la que reside la plantilla en tu FTP. 


<img width="650" height="470" alt="007wl" src="https://github.com/user-attachments/assets/65d2b4a0-8dc0-4acf-97fd-cf80420de50e" />

Si no dispones de espacio FTP para poder subir los archivos, Meteoclimatic pone a tu disposición [varias utilidades para Windows](https://github.com/meteoclimatic/Alba/wiki/Windows) que se encargarán de enviar nuestro archivo Meteoclimatic.htm directamente a los servidores de Meteoclimatic.


## ¿Podemos editar los archivos wlk de Weatherlink?

Los archivos *.wlk de Weatherlink, al estar codificados en formato binario, no son editables por los medios tradicionales.

Para poder editarlos, debemos acudir a herramientas de terceros que nos permitan hacerlo. **La mas conocida es 'EditWlk2** que se puede descargar desde la web de su autor: http://www.meteo-gujan.org/Visiteurs/ (archivo EditWlk2.01.ex_ )

Conviene leer: http://www.meteo-gujan.org/Visiteurs/Doc__EditWlk.html

El archivo descargado hay que renombrarlo como EditWlk2.01.exe

Hay que recordar que es muy aconsejable:
* Antes de nada, realizar una copia de respaldo del archivo afectado
* Trabajar sobre otra copia del archivo afectado en un directorio diferente al de nuestra estación
* Hay que tener cuidado de respetar el formato de cada celda (número o texto); por ejemplo, para una temperatura nó sería válido el valor 14,7ºC y se pueden producir resultados garrafales.
* Se puede insertar una línea en blanco pulsando el botón Insérer ligne
* Pueden exportarse (e importarse) los valores en formato csv
* Para guardar los cambios hay que pesionar en el botón Enregistrer le fichier (wlk)

Una vez que lo hayamos corregido y antes de insertarlo en el subdirectorio de nuestra estación, hay que cerrar el programa Weatherlink.





