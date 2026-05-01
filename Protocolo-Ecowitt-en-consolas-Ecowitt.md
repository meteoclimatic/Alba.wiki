En este artículo vamos a describir como configurar nuestras consolas y pasarelas Ecowitt (y sus clónicas) para enviar datos a Meteoclimatic:

* De manera directa
* Sin intermediarios
* Enviando datos cada minuto
* La pasarela WS6006 no dispone de dicho protocolo, deberás usar el protocolo Wunderground

## Pasos previos

Antes de configurar el envío de nuestros datos a Meteoclimatic, debemos prestar atención a una serie de puntos para evitar problemas posteriores.

### Calibración de la presión absoluta
* **El valor del Offset de la presión absoluta en la consola debe ser cero**

### Altitud declarada en Meteoclimatic
* Comprueba que la altitud declarada en Meteoclimatic es correcta. Es muy importante dado que Meteoclimatic no utiliza la presión relativa que envían estos dispositivos. **Utiliza la presión absoluta, compensado con la temperatura media de las últimas 12 horas y la altitud del sensor barométrico.**

<img alt="Altitud" src="https://github.com/user-attachments/assets/26299afa-2f62-4151-a6cd-7efc60cf01fe" />

### Zona horaria de nuestra consola/pasarela
* Es absolutamente recomendable que la zona horaria de nuestra consola/pasarela esté en UTC. Cada consola o pasarela puede tener una forma diferente de establecer la zona horaria UTC
  * En las consolas tipo WS2910 hay que establecerlo en https://ecowitt.net en la opción Devices del menú principal
  * En las consolas tipo HP2550 se hace en la propia consola
  * En las consolas más modernas y en todas las pasarelas, se puede hacer desde la APP WSView+ o la APP Ecowitt. También lo puedes hacer desde el interface Web de la que disponen algunas consolas y pasarelas.
* En Meteoclimatic es necesario que la configuración de la estación esté en UTC dado que estas estaciones **envían siempre la hora en dicha zona horaria**

<img alt="zona horaria utc" src="https://github.com/user-attachments/assets/3fd4e8c4-b3aa-4544-bf67-bf902f820ebe" />

### Software
* Aunque no es imprescindible, conviene marcar "Sin Software" en la sección "Estación" de la configuración en Meteoclimatic

<img alt="software" src="https://github.com/user-attachments/assets/2046f819-5f03-4856-9086-1dcc7de1c007" />

## Configuración Protocolo Ecowitt en las consolas y pasarelas Ecowitt

Para configurar la consola con los datos necesarios para enviar datos a Meteoclimatic, iremos la configuración de la estación en Meteoclimatic y seleccionaremos la pestaña "API"

<img alt="api-1" src="https://github.com/user-attachments/assets/5ce6de05-a83f-45ca-88de-796338d384f7" />

Al seleccionar API, automáticamente nos saldrá la configuración de las API para los protocolos Ecowitt, Wunderground y API WeatherLink Live

Seleccionamos el Protocolo Ecowitt en el desplagable y tendremos todos los datos que debemos introducir en la consola o la pasarela:

<img width="1210" height="883" alt="api-2" src="https://github.com/user-attachments/assets/f2a89c6f-4b17-414a-b524-11d25c54021c" />

===Configuración de la API===

Para facilitar la configuración de estas estaciones en Meteoclimatic se ha puesto a disposición de los usuarios la web de ayuda https://api.m11c.net

En esta página web, hay dos opciones: Asistente de configuración y Mantenimiento de datos

[[Archivo:Ecowitt-3.jpg|800px]]

*En la pestaña de Asistente de Configuración, Meteoclimatic nos orienta sobre los datos que tendremos que introducir en nuestra consola mediante la APP correspondiente.
*En Mantenimiento de Datos nos ofrece una página para poder modificar los datos extremos de nuestra estación, tanto diarios, mensuales como anuales.

Ahora nos centramos en la de Asistente de Configuración, que es la opción por defecto.

*En el desplegable "Protocolo de envío que vas a usar", indicaremos Ecowitt.
*En el campo "[[Código de estación]] en Meteoclimatic - Rainbow", introduciremos el código de nuestra estación, que hemos visto anteriormente en la [[Ficha de la estacion|ficha de la estación]].
*Y por último, introducimos la [[API-KEY]] que también vemos en la ficha de la estación y que se detalla más arriba.

Así, por ejemplo, si nuestra estación tiene los siguientes datos:
*Código de estación: ESCAT0800000008999Z
*API-KEY: 180c2399-3210-11ab-bb97-02000078ef36

Introduciremos estos datos en la ventana de la izquierda y, en la ventana de la derecha nos aparecerán los datos que tenemos que programar en nuestra consola o pasarela mediante la APP correspondiente.

 ATENCIÓN: Si usas el portapapeles de Windows para copiar el API-KEY, puede
 que te inserte un espacio en blanco al final de la API-KEY, verifica
 que los datos son correctos.

[[Archivo:Ecowitt-4.jpg|800px]]

Estos son los datos a introducir en nuestra consola. Lo haremos mediante la APP WSView+ o la APP Ecowitt

===Configuración API en la consola o pasarela=== 
<br />
A continuación se indica como se introducen estos datos en la consola o pasarela mediante las aplicaciones WSView+ y Ecowitt.

No obstante, os advertimos que es a título informativo, ya que estas aplicaciones para móvil pueden cambiar mucho de una versión a otra.
<br />

====APP WSView+====

En la lista de dispositivo que nos aparece en el inicio de la APP, seleccionamos el que vamos a configurar.

Nos aparece la pantalla principal del dispositivo, hacemos click en "More" arriba a la derecha, seleccionamos "Weather Services".

A continuación en la parte superior de la pantalla nos aparecen los servicios a los que podemos subir datos, vamos desplazándonos a la derecha hasta que vemos "Customized". Hacemos click en "Enable", hacemos click en "Ecowitt" y a continuación introducimos los datos.

Recuerda hacer click en "SAVE" arriba a la derecha. De lo contrario todo el proceso se perderá.
<br /><br>
[[Archivo:wsview1.jpg|250px]][[Archivo:wsview2.jpg|250px]][[Archivo:wsview3.jpg|250px]][[Archivo:wsview4.jpg|250px]]

====APP ECOWITT====

En la APP Ecowitt es parecido pero algo diferente.

En la pantalla principal del dispositivo, hacemos click en los 3 puntos que salen arriba a la derecha, seleccionamos "Others", A continuación hacemos click en "DIY Upload Servers". A continuación seleccionamos "Customized", y por último seleccionamos "Ecowitt" donde dice Protocol Type Same as , y más abajo introducimos los datos.

Recuerda hacer click en "SAVE"

<span style="background-color:red">'''IMPORTANTE: EN LA APP ECOWITT (a diferencia de WSView+), la propia aplicación ya añade el / al principio del campo PATH'''. Por tanto, en la APP Ecowitt no debes escribir "/v2/ew......." sino "v2/ew....". '''Si no prestas atención a esto, la API no funcionará pues llegará con //vw/ew al principio''', lo cual no es problema, pero la APP Ecowitt "se come" el último dígito de la Api Key por lo que no funciona la API</span>

[[Archivo:app-ecowitt-1.jpg|250px]][[Archivo:app-ecowitt-2.jpg|250px]][[Archivo:app-ecowitt-3.jpg|250px]][[Archivo:app-ecowitt-4-2.jpg|250px]]
