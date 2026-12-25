El proceso para el alta de una estación es sencillo y rápido.

Una vez te hayas identificado, debes acceder a tu perfil o al panel de control.

Para acceder al perfil:

<img width=800 src="https://github.com/user-attachments/assets/6c56a977-a98a-48b0-9e05-31aef19897bd" />

<br><br>
Para acceder al panel de control, tienes el enlace junto al de perfil.

A continuación, en el desplegable "Estaciones" selecciona "Nueva Estación"

<img width=800 src="https://github.com/user-attachments/assets/8cfb0371-3f47-481c-ba4a-10653f0f5794" />

<br><br>Aparecerá una nueva pantalla para el alta de la estación:

<img width=800 src="https://github.com/user-attachments/assets/5de662ec-3084-4f4a-94ba-c22ce71da617" />

<br><br>Por favor, lee atentamente el texto que aparece.

Y cuando hayas terminado, antes de pinchar en ENVIAR, comprueba que hayas marcado la opción de Estación Activa. De lo contrario, tu estación estará creada pero no podrá recibir datos.

Una vez creada la estación, te aparecerán automáticamente más opciones:

<img width=800 src="https://github.com/user-attachments/assets/94df0d59-b645-4d95-bbba-62da56750d0b" />


## Información del entorno

En esta página debes indicar información de como y donde está instalada la estación:
- Sensor de Temperatura: Distancias a objetos y al suelo, tipo de superficie y pantalla de protección contra la radiación solar.
- Pluviómetro: Resolución del sensor (no admite valores superiores a 1 mm.) y diámetro. Si tu sensor es háptico y no tiene cono de captación, indica 100 mm.
- Anemómetro: Distancia a objetos y al suelo
- Entorno climático: Tienes 4 valores a elegir. En la propia página tienes una descripción de los mismos.
- Entorno natural: Tipo de terreno y Vegetación. Utilizados para el cálculo de riesgo de incendios.
- Webcam: Si dispone de Webcam puedes indicar la dirección URL donde obtener una imagen de tu webcam. La imagen se insertará en la consola de tu estación en Meteoclimatic. Asegúrate de que la marca "Webcam activa" esté seleccionada.

## Sensores

Aquí puedes activar y desactivar los sensores que dispone tu estación que fueron marcados de forma automática cuando diste de alta la estación y elegiste la marca y modelo.

Especial atención en las estaciones que se venden con sensores por separado en lugar de bloques integrados. 

Revisa que los sensores que están marcados son válidos en tu estación.

Por ejemplo, si tienes una estación Ecowitt sin sensor de presión, o este está averiado, debes desmarcar todas las opciones a la Presión atmosférica. De lo contrario puede que tu estación no aparezca en la lista de estaciones al no superar los controles de calidad de datos.

## Fotografías

En esta página podrás insertar fotografías de tu estación, así como una descripción lo más detallada que desees de los componentes de la misma, su instalación y el entorno donde se encuentra ubicada.

Las fotografías serán como máximo de 3 Megabytes.

**Importante: Las fotografías deben ser de la estación para poder ver la calidad de la instalación, no del pueblo, de la calle o de temas que no tengan que ver con la estación y su instalación.**

## Gestión de datos

En el momento del alta no tienes que hacer nada. Es la base de datos de tu estación, con su historia. Lo utilizarás más adelante, cuando empieces a mandar datos y quieras modificar alguno por algún motivo. También podrás enviar datos de forma masiva en un fichero. O también podrás descargarte toda el historial de datos.

## API

Meteoclimatic te ofrece multitud de formas para enviar los datos de tu estación (tienes una entrada al efecto en esta Wiki)

- Envío con plantillas: Meteobot. Tu ordenador genera una plantilla de datos, lo deja en un servidor Web y Meteoclimatic lo lee periódicamente.
- Envío con plantillas confeccionadas con software de ordenador: Weewx, CumulusMX, etc, con rutinas para Windows y Linux
- Envío directo con Weewx: Si usas Weewx como software de control de la estación, puedes enviar datos sin necesidad de plantilla. Automáticamente en el momento de añadir un registro a tu base de datos de Weewx.
- Envío directo sin necesidad de ordenador mediante la API de Meteoclimatic. Ahora mismo tienes:
  - API Weatherlink
  - Protocolo Ecowitt
  - Protocolo Wunderground
  - API Ecowitt (cloud ecowitt.net)
  - API Wunderground (cloud Wunderground). Próximamente

En esta página de API, puedes seleccionar la que vas a utilizar.utilizar software de ordenador, aquí definirás qué tipo de envío vas a usar.

En la columna de la izquierda tienes una descripción de cada opción de envío por API. 

En la columna de la derecha se solicitarán tus credenciales (Weatherlink, API cloud ecowitt.net y API Wunderground), o te facilitarán los datos que tendrás que introducir en tu consola (Protocolo Ecowitt y Protocolo Wunderground)

<img width=800 src="https://github.com/user-attachments/assets/ded498a8-cc0d-495c-8bfd-c9693d4d1540" />

