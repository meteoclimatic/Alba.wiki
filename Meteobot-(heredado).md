MeteoBOT es el nombre que recibe el robot que realiza las lecturas de datos de las estaciones meteorológicas que los usuarios ponen a disposición de Meteoclimatic.

* Los datos son registrados por Meteobot leyendo el fichero de datos ([La Plantilla](https://github.com/meteoclimatic/Alba/wiki/La-Plantilla-Meteoclimatic-%28heredado%29)) que el usuario genera con un [Software de Gestión de Estaciones Meteorológicas](https://github.com/meteoclimatic/Alba/wiki/Software-de-Gesti%C3%B3n-de-Estaciones-Meteorol%C3%B3gicas) y lo deja disponible en un servidor FTP o WEB, donde es leído por Meteobot. 
* Para activar Meteobot, debes registrar en la configuración de la estación, la URL, link o enlace al fichero de datos:

<img alt="urldelaplantilla" src="https://github.com/user-attachments/assets/78fc365d-e65d-44a8-824f-af735d183141" />

* Meteobot no es un robot de tipo «rastreador» (web spider), es decir, no rastrea la web en búsqueda de datos meteorológicos. Por el contrario, es un robot que actúa solamente si el usuario propietario de una estación meteorológica desea que esta sea la forma de publicar sus datos en Meteoclimatic, y únicamente accede a la dirección en la cual se encuentran sus datos y que el usuario ha indicado a Meteoclimatic. Debido a este tipo de comportamiento, MeteoBOT no obedece las directivas que se puedan publicar en el fichero robots.txt del sitio web.

## Identificación de MeteoBOT
MeteoBOT se podrá encontrar en los logs de acceso a los servidores con la siguiente cadena de agente de usuario:

```
 Mozilla/5.0 (compatible; MeteoBOT/Alba.1.2101; +http://www.meteoclimatic.net/meteobot.html)
```

## Periodicidad de la lectura de datos
### En Alba, Meteobot accede a los datos de cada estación cada 5 minutos**, a diferencia de lo que ocurría en Rainbow que era cada 15 minutos.

## Bloqueo de MeteoBOT
En ocasiones, proveedores con exceso de celo o miedo, bloquean la IP de MeteoBOT, que puede ser también la de Meteoclimatic. En estos casos, Meteoclimatic nada puede hacer para leer estos datos de las estaciones de los usuarios. Si un usuario publica sus datos y estos no aparecen en la web, ni muestra avisos de error en su panel de control, puede ponerse en contacto con Meteoclimatic para encontrar alguna solución al respecto.
