El protocolo Wunderground es el estándar de envío de datos de las estaciones Wifi de bajo coste.

### Hacemos la advertencia que el protocolo Wunderground estándar no facilita alguna información importante, como la precipitación mensual o anual, o la máxima racha de viento diaria. Por ese motivo esta información puede ser errónea, pero es algo que Meteoclimatic no puede solucionar (aunque algunos piensen que sí porque en otros servicios meteorológicos "parece" que lo hacen.

Este protocolo de envío de datos no tiene sentido usarlo más que en estaciones de bajo coste como:

* Bresser (**ojo, no todos los modelos aceptan el envío a servidores meteorológicos que no sean Wunderground**)
* Vevor
* National Geographic
* Algunos modelos de Sainlogic
* Etc

### Las estaciones Ecowitt no deben usar este protocolo. Deben usar el protocolo Ecowitt, que es mucho más completo.

Vamos a describir como configurar las consolas para enviar datos a Meteoclimatic usando el protocolo Wunderground. 

* De manera directa
* Sin intermediarios
* Enviando datos cada minuto o incluso menos en algunas estaciones en las que no se puede configurar la periodicidad de envíos.


## Pasos previos

Antes de configurar el envío de nuestros datos a Meteoclimatic, debemos prestar atención a una serie de puntos para evitar problemas posteriores.

### Calibración de la presión absoluta
* **El valor del Offset de la presión absoluta en la consola debe ser cero**

### Altitud declarada en Meteoclimatic
* Comprueba que la altitud declarada en Meteoclimatic es correcta. Es muy importante dado que Meteoclimatic puede calcular la presión relativa que envían estos dispositivos. **Utiliza la presión absoluta, compensado con la temperatura media de las últimas 12 horas y la altitud del sensor barométrico.**.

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

Seleccionamos el Protocolo Ecowitt en el desplagable y tendremos todos los datos que debemos introducir en la consola o la pasarela, incluyendo el nombre del servidor, el código de estación, la APIkey, el puerto de destino y la frecuencia de envíos.

<img alt="api-2" src="https://github.com/user-attachments/assets/f2a89c6f-4b17-414a-b524-11d25c54021c" />

Ahora solo queda introducir estos datos en la consola o pasarela, mediante la APP WSView+, la APP Ecowitt o el interface WEB que muchas consolas y pasarelas disponen para facilitar este trabajo.

A continuación se indica como se introducen estos datos en la consola o pasarela mediante las aplicaciones WSView+ y Ecowitt.

### No obstante, advertimos que es a título informativo, ya que estas aplicaciones para móvil pueden cambiar mucho de una versión a otra.

## Interface WEB
Una vez entramos en la página de configuración del interface Web de la consola o pasarela, seleccionamos Weather Services

<img width="500" alt="webui-1" src="https://github.com/user-attachments/assets/2b2696e9-510d-4b7e-86a9-f0a2c5f6dffc" />
<img width="500" alt="webui-2" src="https://github.com/user-attachments/assets/f8fd9e27-631d-4539-b825-884bc51fbd7d" />

* Bajamos hasta la sección Customized
* Seleccionamos "Customized Enable"
* Seleccionamos "Protocol Type Same As Ecowitt"
* Introduciremos los datos de Hostname, Path, Port y Upload Interval

Recuerda grabar los cambios usando el botón "SAVE"

## APP WSView+

En la pantalla principal del dispositivo, hacemos click en "More" arriba a la derecha, seleccionamos "Weather Services".

A continuación en la parte superior de la pantalla nos aparecen los servicios a los que podemos subir datos, vamos desplazándonos a la derecha hasta que vemos "Customized". Hacemos click en "Enable", hacemos click en "Ecowitt" y a continuación introducimos los datos.

Recuerda hacer click en "SAVE" arriba a la derecha. De lo contrario todo el proceso se perderá.
<br /><br>


## APP ECOWITT

En la APP Ecowitt es parecido pero algo diferente.

En la pantalla principal del dispositivo, hacemos click en los 3 puntos que salen arriba a la derecha, seleccionamos "Others", A continuación hacemos click en "DIY Upload Servers". A continuación seleccionamos "Customized", y por último seleccionamos "Ecowitt" donde dice Protocol Type Same as , y más abajo introducimos los datos.

Recuerda hacer click en "SAVE"

### IMPORTANTE: EN LA APP ECOWITT, la propia aplicación ya añade el / al principio del campo PATH. Por tanto, en la APP Ecowitt no debes escribir "/v3/station/......." sino "v3/station/....". 