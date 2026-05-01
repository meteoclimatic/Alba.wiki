La plantilla es un fichero de texto que contiene los datos meteorológicos para ser enviados a Meteoclimatic.

Las plantillas son generadas por los diferentes software utilizados por los observadores para gestionar sus estaciones meteorológicas.

Actualmente las plantillas son usadas por estaciones que envían datos mediante estos sistemas:

* [Meteobot](https://github.com/meteoclimatic/Alba/wiki/Meteobot-%28heredado%29)
* [Envío con API Meteoclimatic V3](https://github.com/meteoclimatic/Alba/wiki/Env%C3%ADo-con-API-Meteoclimatic-V3)

Las estaciones meteorológicas que envían datos directamente desde su consola (protocolo Ecowitt, protocolo Wunderground, etc) o mediante APIs de terceros (WeatherLink Live, Cloud Ecowitt.net, etc) no utilizan estas plantillas ya que tienen su propio formato de datos que es interpretado directamente por Meteoclimatic

Cada software de gestión dispone de su propia plantilla, en la que se incluyen tanto las etiquetas requerida por Meteoclimatic, como las webtag o etiquetas usadas por cada software para saber que dato tienen que incluir en el fichero de datos.

Una vez hemos dado de alta nuestra estación en Meteoclimatic podremos descargar la plantilla usando el botón habilitado al efecto:

<img alt="descargar plantilla" src="https://github.com/user-attachments/assets/a3e1f61b-e81c-4c8d-bc09-b2aef1548565" />

Un modelo de plantilla es el siguiente :

```
*VER=DATA2
*COD=<código de estación>
*SIG=<token>
*UPD=<fecha DD-MM-YYYY HH:MM)
*TMP=<temperatura Celsius>
*WND=<viento actual en kmh>
*AZI=<Dirección del viento actual en grados o abreviaturas N,NE,NNE, etc> 
*BAR=<Presión, proporcionado en hPa>
*HUM=<Humedad relativa, en tanto por ciento>
*SUN=<Radiación Solar, en Vatios por metro cuadrado>
*UVI=<Índice UV>
*DHTM=<Valor máximo diario de temperatura>
*DLTM=<Valor mínimo diario de temperatura>
*DHHM=<Valor máximo diario de humedad>
*DLHM=<Valor mínimo diario de humedad>
*DHBR=<Valor máximo diario de presión>
*DLBR=<Valor mínimo diario de presión>
*DGST=<Valor máximo de velocidad del viento diario>
*DSUN=<Valor máximo diario de índice de radiación solar>
*DHUV=<Valor máximo diario de indice de rayos UVA>
*DPCP=<Valor total de precipitación del día>
*WRUN=<Distancia recorrida por el viento en el día>
*MHTM=<Valor máximo mensual de temperatura>
*MLTM=<Valor mínimo mensual de temperatura>
*MHHM=<Valor máximo mensual de humedad>
*MLHM=<Valor mínimo mensual de humedad>
*MHBR=<Valor máximo mensual de presión>
*MLBR=<Valor mínimo mensual de presión>
*MSUN=<Valor máximo mensual de índice solar>
*MHUV=<Valor máximo mensual de índice de rayos UV>
*MGST=<Valor máximo mensual de velocidad de viento>
*MPCP=<Precipitación total acumulada en el mes en curso>
*YHTM=<Valor Máximo de temperatura del año natural en curso>
*YLTM=<Valor mínimo de temperatura del año natural en curso>
*YHHM=<Valor máximo de humedad del año natural en curso>
*YLHM=<Valor mínimo de humedad del año natural en curso>
*YHBR=<Valor máximo de presión del año natural en curso>
*YLBR=<Valor mínimo de presión del año natural en curso>
*YGST=<Valor máximo de velocidad de viento del año natural en curso>
*YSUN=<Valor máximo de índice solar del año natural en curso>
*YHUV=<Valor máximo de índice de rayos UVA del año natural en curso>
*YPCP=<Valor de precipitación total acumulada en el año natural en curso>
*EOT*
```

Un ejemplo casi real:

```
*VER=DATA2
*COD=M9999 
*UPD=1-5-2026 08:00 
*TMP=7,6 
*WND=3 
*AZI=228 
*BAR=1021,7 
*HUM=88 
*SUN=92 
*UVI=0,0 
*DHTM=9,5 
*DLTM=5,5 
*DHHM=92 
*DLHM=80 
*DHBR=1022,9 
*DLBR=1020,7 
*DGST=6 
*DPCP=0,0 
*MHTM=18,8 
*MLTM=4,1 
*MHHM=96 
*MLHM=44 
*MHBR=1027,7 
*MLBR=1007,8 
*MGST=45 
*MPCP=46,3 
*YHTM=23,4 
*YLTM=-3,2 
*YHHM=97 
*YLHM=22 
*YHBR=1033,1 
*YLBR=987,7 
*YGST=64 
*YPCP=252,0 
*WRUN= 
*DSUN= 
*MSUN= 
*YSUN= 
*DHUV= 
*MHUV= 
*YHUV= 
*HUV= 
*EOT*
```

* Los decimales se pueden representar con comas o puntos
* Puedes prescindir de los valores máximos y mínimos diarios, mensuales y anuales. '''EXCEPTO LOS DE PRECIPITACIÓN''' 
* Si no incluyes los valores máximos y mínimos, los calculará Meteoclimatic, '''EXCEPTO LOS DE PRECIPITACIÓN'''. Pero ten en cuenta que los máximos y mínimos los calculará Meteoclimatic con los datos enviados por ti periódicamente, por lo que no serán totalmente exactos.

