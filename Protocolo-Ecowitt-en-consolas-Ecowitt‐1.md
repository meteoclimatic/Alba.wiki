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

### Zona horaria de nuestra consola
* Es absolutamente recomendable que la zona horaria de nuestra consola esté en UTC. Cada consola o pasarela puede tener una forma diferente de establecer la zona horaria UTC
* En Meteoclimatic es **obligatorio** que la configuración de la estación esté en UTC dado que estas estaciones no envían información de la hora de los datos, enviando un escueto "dateutc = now"

<img alt="zona horaria utc" src="https://github.com/user-attachments/assets/3fd4e8c4-b3aa-4544-bf67-bf902f820ebe" />

### Software
* Aunque no es imprescindible, conviene marcar "Sin Software" en la sección "Estación" de la configuración en Meteoclimatic

<img alt="software" src="https://github.com/user-attachments/assets/2046f819-5f03-4856-9086-1dcc7de1c007" />

## Configuración Protocolo Wunderground en la consola

Para configurar la consola con los datos necesarios para enviar datos a Meteoclimatic, iremos la configuración de la estación en Meteoclimatic y seleccionaremos la pestaña "API"

<img alt="api-1" src="https://github.com/user-attachments/assets/5ce6de05-a83f-45ca-88de-796338d384f7" />

Al seleccionar API, automáticamente nos saldrá la configuración de las API para los protocolos Ecowitt, Wunderground y API WeatherLink Live

Seleccionamos el Protocolo Wunderground en el desplagable y tendremos todos los datos que debemos introducir en la consola o la pasarela, incluyendo el nombre del servidor, el código de estación, la APIkey, el puerto de destino y la frecuencia de envíos.

## Hacer mención a la presión

Ahora solo queda introducir estos datos en la consola o pasarela, mediante la APP que utilice tu consola
