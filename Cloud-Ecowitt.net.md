<!-- <img width="450" height="338" alt="EN CONSTRUCCION" src="https://github.com/user-attachments/assets/99034a1b-1b40-4f39-9edf-8d7ac9d1e745" /> -->

Con la entrada en funcionamiento de Alba, Meteoclimatic te ofrece la posibilidad de enviar datos desde tu estación Ecowitt o compatible sin tocar absolutamente nada en la configuración de la consola/pasarela. Para ello, se utilizan los datos que están almacenados en ecowitt.net a los que Meteoclimatic accede mediante la API que Ecowitt tiene especialmente dedicada para este asunto.

Este sistema está especialmente indicado para este tipo de estaciones:
* Estaciones remotas donde tocar cualquier parámetro de la consola o pasarela es muy dificultoso, dado que hay que desplazarse hasta el punto donde se encuentra instalada la estación.
* Estaciones que ya tienen utilizado el único servidor personalizado para envío que permite Ecowitt en sus dispositivos. Por ejemplo, puede estar enviando datos a una instalación de Home Assistant o similares.

## Limitaciones del envío de datos mediante el Cloud Ecowitt.net
Ecowitt no impone ninguna limitación en cuanto a los datos que facilita. Pero, a Julio de 2026, el sistema tiene ciertas limitaciones:

* Los datos que facilita son muchos, pero siempre son los datos del momento en el que se hace la lectura.
* No facilita datos de extremos, como máxima o mínima temperatura del día, máxima o mínima humedad del día, etc, etc.
* Si facilita los datos de precipitación del día, la mensual y la anual

Meteoclimatic accede cada 5 minutos a la API de Ecowitt para recuperar datos.

Por tanto, los datos que se capturan son los "datos actuales" del momento en el que se accede a dicha API y se obtienen esos datos.

Esto provoca que los datos de máximos y mínimos, como temperatura, humedad, presión y viento podrán sufrir ciertas desviaciones, como consecuencia de que Ecowitt no facilita esos extremos en la API V3. En realidad las desviaciones serán mínimas. El viento posiblemente si se vea más afectado. Pero no es nada que no se pueda modificar posteriormente en la base de datos de Meteoclimatic.

## Como enviar datos a Meteoclimatic con los datos del Cloud de Ecowitt

Este procedimiento es muy sencillo.

Antes de nada, necesitas solo 3 datos que podrás encontrar en tu cuenta de https://ecowitt.net
* Dirección MAC de la consola o pasarela (en el caso de dispositivos Wifi) o IMEI (en el caso de dispositivos 3G/4G)
* Api Key
* Application Key

**Si no los conoces, no te preocupes, más abajo te diremos como obtenerlos. Es extremadamente sencillo.**

Para introducir los datos, ve a la configuración de la estación y pulsa en la pestaña **API**

<img width="800" src="https://github.com/user-attachments/assets/31696dbd-f6d7-4ca0-b9fa-3d8e59c437a8" />

En el desplegable titulado "Protocolo de envío que vas a utilizar", selecciona "Ecowitt Cloud", automáticamente se desplegarán los campos necesarios para introducir más datos.

* En identificador, debes seleccionar si vas a introducir una MAC (estaciones Wifi) o un IMEI (estaciones 3G/4G)
* En API Key debes introducir el Api Key que te haya asignado Ecowitt
* En Application Key debes introducir el Application Key que te haya asignado Ecowitt

<img width="600" src="https://github.com/user-attachments/assets/f0468a03-db59-402a-a3eb-d073515988ca" />

Tan solo te queda seleccionar la opción de "Guardar". Al hacerlo te saldrá un mensaje confirmando que se ha grabado y que Meteoclimatic accederá periódicamente para leer los datos.

Y ya está.


***

Como las estaciones que envían datos mediante el Protocolo Ecowitt o el Protocolo Wunderground, además de configurar el envío de nuestros datos a Meteoclimatic, debemos prestar atención a una serie de puntos para evitar problemas posteriores.

### Calibración de la presión absoluta
* **El valor del Offset de la presión absoluta en la consola o pasarel debe ser cero**

### Altitud declarada en Meteoclimatic
* Comprueba que la altitud declarada en Meteoclimatic es correcta. Es muy importante dado que Meteoclimatic no utiliza la presión relativa que envían estos dispositivos. **Utiliza la presión absoluta, compensada con la temperatura media de las últimas 12 horas y la altitud del sensor barométrico.**

<img alt="Altitud" src="https://github.com/user-attachments/assets/26299afa-2f62-4151-a6cd-7efc60cf01fe" />

### Zona horaria de nuestra consola/pasarela
Debes indicar la zona horaria en la que envías datos.

Si tu estación está en UTC, indica UTC, si está en otra zona, indica la zona en la que envías datos. De lo contrario habrá problemas.

Puedes consultar la zona horaria en ecowitt.net, entrando en "Devices" tal como se ha dicho un poco más arriba.

O si prefieres un sistema más rápido, abre una ventana en tu navegador e introduce esta URL

`https://api.ecowitt.net/api/v3/device/list?api_key=tuapikeydeecowitt&application_key=tuapplicationkeydeecowitt`

Te devolverá la lista de estaciones con diversa información, entre ellas la zona horaria.

Si alguna te aparece con GMT, recuerda que GMT y UTC son "lo mismo"

`{
  "code": 0,
  "msg": "éxito",
  "time": "1784225816",
  "data": {
    "total": 4,
    "totalPage": 1,
    "pageNum": 1,
    "list": [
      {
        "id": XXXXX,
        "name": "XXXXXXXXXXXXX",
        "mac": "XX:XX:XX:XX:XX:XX",
        "type": 1,
        "date_zone_id": "UTC",
        "createtime": 1773215833,
        "longitude": -3,
        "latitude": 40,
        "stationtype": "GW3000A_V1.2.2",
        "iotdevice_list": []
      },
      {
        "id": XXXXXX,
        "name": "xxxxxxxx",
        "mac": "XX:XX:XX:XX:XX:XX",
        "type": 1,
        "date_zone_id": "Etc/UTC",
        "createtime": 1721925418,
        "longitude": -3,
        "latitude": 40,
        "stationtype": "GW2000A_V3.3.2",
        "iotdevice_list": []
      }`

### Software
* Aunque no es imprescindible, conviene marcar "Sin Software" en la sección "Estación" de la configuración en Meteoclimatic

<img alt="software" src="https://github.com/user-attachments/assets/2046f819-5f03-4856-9086-1dcc7de1c007" />


***

## Como obtener los datos de MAC/IMEI, Api Key y Application Key

Todos los datos necesarios, los puedes obtener de la web https://ecowitt.net

Para ello, debes acceder a tu cuenta en https://ecowitt.net 

Una vez identificados correctamente, lo que vemos es el escritorio.

<img src="https://github.com/user-attachments/assets/39a9e072-4199-4f81-84ee-3338529c7c05" />

Para obtener la dirección MAC o el IMEI de la consola o pasarela, debes pulsar en el menú que está en la parte superior izquierda (3 rayas)

Veremos el siguiente menú. Selecciona "Devices"

<img src="https://github.com/user-attachments/assets/a0b1a788-31a8-4f78-b4a0-c6d6cb990b80" />

A continuación aparecerán todas las consolas y pasarelas que tenemos registradas. Nos fijaremos en la que queremos utilizar para enviar datos a Meteoclimatic.

<img src="https://github.com/user-attachments/assets/5b22f72b-d89c-4333-9e80-3330d2bae85c" />

Apunta la dirección MAC o el código IMEI.

Para obtener la Api Key o la Application Key, desde el escritorio, seleccionaremos el menú que aparece en el extremo opuesto del escritorio, arriba a la derecha, aparecerá nuestro nombre de usuario y un icono de imagen de cuenta. Posiciónate sobre ellos y aparecerá un desplegable. Selecciona "Profile"

<img src="https://github.com/user-attachments/assets/7c4933b4-053d-4e73-8bc4-b1d423c72b4e" />

Al seleccionar "Profile" nos aparecerá la siguiente pantalla con todos los datos necesarios. En esta imagen de muestra, el usuario ya tenía generada una Api Key y una Application Key. Tan solo habría que copiarlas para terminar el proceso.

<img src="https://github.com/user-attachments/assets/39d9a2c0-302f-439a-bac6-89fb5a107ee7" />

Si no están generadas, el proceso es muy simple:
* Haces click sobre Create ApiKey. Te preguntará por "Label", pon el nombre que quieras, por ejemplo "Meteoclimatic". Dado que puedes tener múltiples Apikey y Application Key, la etiqueta te sirve para identificarlos. Selecciona Api Key en Type. Al pulsar en "Save" la web de Ecowitt te generará un Api Key que podrás ver a continuación.
* Tras generar el Api Key, tenemos que generar el Application Key. El proceso es idéntico. En Label puedes poner Meteoclimatic, en Type tienes que indicar Application Key y tendrás que poner una descripción, por por ejemplo "envío a Meteoclimatic". Pulsa en "Save y habrás terminado el proceso.
































