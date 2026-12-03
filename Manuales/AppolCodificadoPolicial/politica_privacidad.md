# Política de Privacidad y Tratamiento de Datos
**APPOL Codificado Policial**

*Última actualización: 22 de octubre de 2026*

La presente Política de Privacidad establece los términos en los que **APPOL Codificado Policial** (en adelante, la "Aplicación") protege y trata la información de los usuarios que hacen uso de la aplicación móvil disponible en Google Play Store.

El diseño fundamental de la Aplicación responde a una arquitectura **100% Offline-First y de Máxima Minimización de Datos** (*Privacy by Design*), garantizando que las consultas profesionales y apuntes operativos permanezcan en el control exclusivo del usuario en su propio dispositivo.

---

## 1. Responsable del Tratamiento

* **Aplicación**: APPOL Codificado Policial (Paquete: `es.appol.codpolicial`)
* **Desarrollo**: Herramienta técnica y profesional independiente
* **Contacto de soporte y privacidad**: `soporte.appol@gmail.com` *(o la dirección oficial de contacto del desarrollador)*

---

## 2. Naturaleza de la Aplicación y Aviso de No Vinculación Gubernamental

En cumplimiento de las directrices y políticas para desarrolladores de Google Play sobre aplicaciones gubernamentales (*Government Apps Policy*):

1. **Herramienta Independiente**: La Aplicación es un software de desarrollo privado e independiente concebido como instrumento técnico de consulta doctrinal y operativa.
2. **Ausencia de Representación Oficial**: La Aplicación **NO** representa, **NO** está afiliada, **NO** está autorizada ni cuenta con relación contractual con ningún organismo gubernamental, ministerio, ayuntamiento, fuerza o cuerpo de seguridad del Estado (Policía Local, Guardia Civil, Policía Nacional o autonómicas).
3. **Fuentes de Información Pública**: La información legislativa y sancionadora compilada procede exclusivamente de diarios oficiales y fuentes de libre acceso público:
   - **Boletín Oficial del Estado (BOE)**: [https://www.boe.es](https://www.boe.es)
   - **Dirección General de Tráfico (DGT)**: [https://www.dgt.es](https://www.dgt.es)
   - **Ministerio de Transportes y Movilidad Sostenible**: [https://www.transportes.gob.es](https://www.transportes.gob.es)

---

## 3. Datos Tratados en el Dispositivo (On-Device Data)

La Aplicación está diseñada para funcionar sin necesidad de crear cuentas, registros de usuario, contraseñas ni inicios de sesión.

Todos los datos generados por el usuario se almacenan **única y exclusivamente en la memoria local y privada del dispositivo** mediante SQLite y las preferencias protegidas del sistema Android (`SharedPreferences`):

* **Infracciones Favoritas**: Lista de preceptos marcados con estrella para acceso rápido.
* **Notas de Patrulla**: Observaciones personales, recordatorios para atestados o anotaciones operativas redactadas por el agente en la ficha de cada artículo.
* **Configuración del Buscador**: Opciones seleccionadas (búsqueda avanzada AND, palabras completas, profundizar campos, modo de sinónimos y formato de visualización).

> **Garantía de Confidencialidad**: Ninguno de estos datos (notas, favoritos o consultas) se envía, transmite, respalda ni sincroniza con servidores externos del desarrollador ni de terceros. El desarrollador no tiene acceso a sus notas ni al historial de uso de la aplicación.

---

## 4. Datos Sensibles que NO se Recopilan

Para garantizar la máxima seguridad en intervenciones en vía pública y evitar cualquier brecha de seguridad:

* **NO se solicitan ni tratan datos de ciudadanos**: La Aplicación no incluye formularios de filiación, DNI, nombres de infractores ni matrículas.
* **NO se accede a la ubicación geográfica (GPS)**: La aplicación no solicita permisos de geolocalización.
* **NO se accede a sensores ni archivos privados**: No se requiere acceso a la cámara, micrófono, lista de contactos, calendario ni almacenamiento externo del terminal.
* **NO se recopilan datos biométricos ni de salud**.

---

## 5. Permisos de Red y Servicios de Terceros

La Aplicación declara en su manifiesto únicamente los permisos estándar de conectividad de red:
* `android.permission.INTERNET`
* `android.permission.ACCESS_NETWORK_STATE`

Estos permisos se utilizan exclusivamente para los siguientes propósitos técnicos:

### A. Sincronización Opcional de Actualizaciones Legislativas (OTA)
* La aplicación puede realizar peticiones seguras mediante protocolo cifrado **HTTPS** al servidor backend (Supabase PostgreSQL) con el único fin de consultar si existe una versión más reciente de la base de datos de leyes (ej. nuevas reformas como el RD 518/2026 o el Baremo de Transportes v7.2).
* Durante esta comprobación **no se envía ningún dato identificativo personal** del usuario ni el contenido de sus notas o búsquedas.

### B. Publicidad de Terceros (Google AdMob)
En caso de que la versión distribuida tenga activada la monetización mediante anuncios de Google:
* La aplicación integra el SDK oficial de **Google Mobile Ads (AdMob)**.
* Google AdMob puede recopilar y procesar identificadores del dispositivo (como el ID de publicidad de Android / AAID), direcciones IP con fines de geolocalización a nivel de país o ciudad, datos técnicos de diagnóstico de red y estadísticas de impresión de anuncios para prevenir fraude y servir publicidad.
* Puede consultar cómo trata Google estos datos en la [Política de Privacidad de Google](https://policies.google.com/privacy) y en las [Políticas de Google AdMob](https://support.google.com/admob/answer/6128543).
* **Control del usuario**: El usuario puede restablecer o deshabilitar su identificador de publicidad en cualquier momento desde los ajustes de su teléfono Android: `Ajustes > Google > Anuncios > Restablecer o Eliminar ID de publicidad`.

---

## 6. Seguridad de la Información

Implementamos medidas técnicas rigurosas para proteger los datos:
* **Aislamiento Sandbox de Android**: Los datos locales se almacenan en el directorio privado de la aplicación, inaccesible para otras apps instaladas en el terminal salvo en dispositivos modificados (*root*).
* **Cifrado en Tránsito**: Cualquier comunicación de sincronización legal o conexión a los servicios de Google utiliza cifrado estricto de última generación **TLS/HTTPS**.
* **Integridad de Código**: La aplicación se compila y firma digitalmente bajo los estándares oficiales de Google Play App Signing.

---

## 7. Retención, Control y Eliminación de Datos

El usuario ostenta en todo momento el control absoluto sobre sus datos locales:

1. **Restablecer Búsqueda**: La app cuenta con un botón en la pantalla de Ajustes para reiniciar los parámetros de búsqueda a sus valores predeterminados.
2. **Vaciar Favoritos y Notas**: El usuario puede eliminar selectiva o masivamente todas sus infracciones favoritas y notas almacenadas desde la propia aplicación.
3. **Limpieza de Caché**: La aplicación permite optimizar la base de datos SQLite y vaciar la memoria temporal en cualquier instante.
4. **Eliminación Definitiva**: Si el usuario desinstala la aplicación de su dispositivo Android, el sistema operativo elimina inmediatamente de forma irreversible todos los datos locales, notas, configuraciones y favoritos asociados.

---

## 8. Privacidad de Menores

La Aplicación está dirigida exclusivamente a profesionales del sector de la seguridad, tráfico, movilidad y transportes (mayores de 18 años). No recopilamos conscientemente ningún tipo de información relativa a menores de 13 o 16 años.

---

## 9. Derechos del Usuario (RGPD y LOPDGDD)

De conformidad con el Reglamento General de Protección de Datos (RGPD UE 2016/679) y la Ley Orgánica 3/2018 (LOPDGDD):
* Dado que el desarrollador no almacena datos personales ni identificadores en servidores centrales que permitan asociar un perfil a una persona física determinada, la mayoría de los derechos de acceso, rectificación y supresión se ejercen directamente de forma instantánea por el propio usuario dentro de la interfaz de la Aplicación.
* Para cualquier duda, aclaración o consulta en materia de privacidad y tratamiento de datos, puede contactar al canal oficial: `soporte.appol@gmail.com`.

---

## 10. Modificaciones de esta Política

Nos reservamos el derecho de actualizar la presente Política de Privacidad para adaptarla a novedades legislativas, cambios jurisprudenciales o mejoras funcionales de la Aplicación. Toda modificación se reflejará con una nueva fecha de "Última actualización" en este documento y dentro de la propia aplicación móvil.

---
*Fin del documento de Política de Privacidad.*
