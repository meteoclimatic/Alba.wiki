El mundo está lleno de horarios diferentes. Y es un galimatías.

Un país puede usar un horario diferente a otro. E incluso en el mismo país puede haber horarios diferentes, como en España con las Islas Canarias.

Tradicionalmente, desde el inicio de Meteoclimatic, se usaba el horario UTC como norma para todas las estaciones. Esto conllevaba cierta confusión entre determinados usuarios que no entendían el concepto de unificación de horarios.

Ahora, en Alba, los usuarios pueden usar el horario que deseen. Pueden elegir enviar los datos en UTC o en la zona horaria que les corresponda sin mayor problema.

Alba traducirá los datos y los almacenará internamente, en la base de datos, siempre en UTC para mantener una base de datos consistente.

Pero los datos serán mostrados en la zona horaria que corresponda a la ubicación de la estación.

Es decir, si una estación envía los datos en UTC, y se encuentra en España Peninsular, los datos serán mostrados en la hora local (CET en invierno, CEST en verano), por lo que los datos mostrados respetarán el día civil sin tener en cuenta los desfases con la hora UTC.

### El único requisito es que la hora utilizada para enviar los datos y la hora de la configuración de la estación en Meteoclimatic, debe coincidir siempre.

Es decir, si una estación envía los datos en hora civil de España Peninsular, la configuración de la estación en Meteoclimatic debe ser la misma

<img width="1714" height="430" alt="1" src="https://github.com/user-attachments/assets/c4e62c91-3b0d-49ea-bdfa-1a476bc27c20" />
