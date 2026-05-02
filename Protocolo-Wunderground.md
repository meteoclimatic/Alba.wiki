El protocolo Wunderground es el estándar de envío de datos de las estaciones Wifi de bajo coste.

### Hacemos la advertencia que el protocolo Wunderground estándar no facilita alguna información importante, como la precipitación mensual o anual, o la máxima racha de viento diaria. Por ese motivo esta información puede ser errónea, pero es algo que Meteoclimatic no puede solucionar (aunque algunos piensen que sí porque en otros servicios meteorológicos "parece" que lo hacen.

Este protocolo de envío de datos no tiene sentido usarlo más que en estaciones de bajo coste como:

* Bresser 
* Vevor
* National Geographic
* Algunos modelos de Sainlogic
* Etc

### Es importante saber que no todos los modelos  de estas marcas aceptan el envío a servidores meteorológicos que no sean Wunderground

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
* En Meteoclimatic es oligatorio que la configuración de la estación esté en UTC 

### Software
* Aunque no es imprescindible, conviene marcar "Sin Software" en la sección "Estación" de la configuración en Meteoclimatic

<img alt="software" src="https://github.com/user-attachments/assets/2046f819-5f03-4856-9086-1dcc7de1c007" />

## Configuración Protocolo Wunderground en las consolas

Para configurar la consola con los datos necesarios para enviar datos a Meteoclimatic, iremos la configuración de la estación en Meteoclimatic y seleccionaremos la pestaña "API"

<img alt="api-1" src="https://github.com/user-attachments/assets/5ce6de05-a83f-45ca-88de-796338d384f7" />

Al seleccionar API, automáticamente nos saldrá la configuración de las API para los protocolos Ecowitt, Wunderground y API WeatherLink Live

Seleccionamos el Protocolo Wunderground en el desplegable y tendremos todos los datos que debemos introducir en la consola, incluyendo el nombre del servidor, el código de estación, la APIkey, el puerto de destino y la frecuencia de envíos.

<img alt="wunderground" src="https://github.com/user-attachments/assets/ce0d44df-5e6f-4fac-a926-33e864354a28" />

Como puedes observar, aparece un campo llamado "Calibración del barómetro". Aquí tienes que indicar el offset de presión relativa que has introducido en tu consola para calcular la presión relativa. NO EL OFFSET DE PRESIÓN ABSOLUTA. **Si no sabes ese valor, o no sabes como obtenerlo introduce la letra W en ese campo. **

Ahora solo queda introducir estos datos en la consola o pasarela, mediante la APP que utilice la consola. 

### ATENCIÓN. HAY CONSOLAS QUE NO ADMITEN INTRODUCIR EL CAMPO PATH Y ASUMEN AUTOMÁTICAMENTE EL QUE MARCÓ WUNDERGROUND POR DEFECTO. NO TE PREOCUPES.
### Si es tu caso, introduce el Hostname, el Station ID, la Station Key, el puerto y el upload interval como se indica en la pantalla API de la configuración 