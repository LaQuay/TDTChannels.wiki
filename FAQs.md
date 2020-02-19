## FAQS
### [2.1 ¿Porqué hay varios enlaces para una misma cadena?](https://github.com/LaQuay/TDTChannels/wiki/FAQs#porqu%C3%A9-hay-varios-enlaces-para-una-misma-cadena)
### [2.2 Diferencia entre una emisión GEO y no GEO](https://github.com/LaQuay/TDTChannels/wiki/FAQs#diferencia-entre-una-emisi%C3%B3n-geo-y-no-geo)
### [2.3 Sólo hay un enlace por stream, más calidad?](https://github.com/LaQuay/TDTChannels/wiki/FAQs#s%C3%B3lo-hay-un-enlace-por-stream-m%C3%A1s-calidad)
### [2.4 Obtener un enlace m3u8 de un sitio web](https://github.com/LaQuay/TDTChannels/wiki/FAQs#obtener-un-enlace-m3u8-de-un-sitio-web)
***

### 2.1 - ¿Porqué hay varios enlaces para una misma cadena?
Pueden ser diferentes motivos. El más común es que el explicado en la sección [2.2 Diferencia entre una emisión GEO y no GEO](https://github.com/LaQuay/TDTChannels/wiki/FAQs#diferencia-entre-una-emisi%C3%B3n-geo-y-no-geo). Aunque también puede ser debido a que se emita en dos calidades diferentes.

### 2.2 - Diferencia entre una emisión GEO y no GEO.
Un enlace está geolocalizado (GEO, solo España), y otro no (GLOBAL).

**Resumen**
- Se emite en general por el canal NO GEO, abierto a todo el mundo.
- Cuando hay algo GEO, se emite por el GEO, y los NO GEO dejan de ir (o repiten contenido).

**¿Si vivo en España solo tengo que usar el geolocalizado, no?**
NO. Además depende del canal, es decir, si la cadena de televisión tiene los derechos de emisión de un programa solo para España pues utilizará el enlace GEO, si tiene los derechos para todo el mundo pues utilizará el enlace GLOBAL.

**¿Y si vivo fuera de España que enlace utilizo?**
Si vives fuera de España solo puedes usar el enlace GLOBAL, el GEO te da igual porque en ninguna situación te va a funcionar mientras tu IP siga estando fuera de España. Solo podrás ver lo que emitan por el enlace GLOBAL.

**¿Y porque en los enlaces emiten cosas distintas?**
No emiten cosas distintas, solo las reproducen, pueden darse 2 situaciones:
1. Los enlaces son DVR, son enlaces con los que puedes rebobinar el canal entre 1 y 4 horas, si uno de los dos enlaces deja de emitir y pasa al otro (GEO a GLOBAL o viceversa) entonces se verá lo que se ha emitido las horas anteriores a que se dejase de emitir por ese enlace.
2. Emite 40 segundos y se para, estos 40 segundos son los últimos 40 segundos que se han emitido por ese enlace, en este caso tendrás que cambiar por el otro enlace.

### 2.3 - Sólo hay un enlace por *stream*, más calidad?
La lista tiene enlaces adaptativos, siempre que es posible. En un mismo enlace hay varios streamings a diferentes resoluciones y _bitrates_. Así el reproductor _IPTV_ que uses se puede adaptar a la mejor calidad de vídeo según vaya la conexión a Internet. En algunos reproductores puedes elegir el _bitrate_ a mano (como en _smplayer_).

Otra opción de forzar que siempre salga en HD es abrir el enlace adaptativo con el _Notepad_ y extraerle el enlace HD.

### 2.4 - Obtener un enlace m3u8 de un sitio web
_Usando Firefox_
1) Ver el stream en el navegador
2) Abrir "Consola web" (Ctrl+May+K)
3) Seleccionar la pestaña "Red"
4) Escribir "m3u8" (sin comillas) en el filtro
5) Recargar la página con el stream
6) Copiar la URL del 1r archivo .m3u8 que aparezca