Si utilizas FOSHKplugin, puedes reenviar datos a Meteoclimatic siempre y cuando los envíes sin manipularlos

La configuración del reenvío sería:

<code>[Forward]
FWD_ENABLE = True
FWD_CMT = Forward for Meteoclimatic API V3 in EW protocol
FWD_URL = http://api.meteoclimatic.com/v3/station/wxupdate/codigoestacion/apikey
FWD_TYPE = EWRAW
FWD_STATUS = False</code>

<br><br>

Más información sobre el reenvío con FOSHKplugin en https://wiki.loxberry.de/plugins/foshkplugin/foshkplugin_generic_version#fwdexamples

Gracias a Alpha13 por la sugerencia
