<p align="center">
  <img src="assets/app_icon.png" alt="Icono oficial de Audioguía" width="110" />
</p>

# Manual de Usuario — Audioguía

<p align="center">
  <img src="assets/feature_banner.jpg" alt="Banner oficial de Audioguía" width="100%" />
</p>

> **Tu guía turístico personal, inteligente y sin complicaciones**  
> Versión del documento adaptada a la aplicación **Audioguía** para Android.

---

## 1. Bienvenida y Resumen

**Audioguía** convierte tu teléfono en un guía turístico de bolsillo. A diferencia de otras aplicaciones que solo muestran un mapa o te avisan por distancia aproximada, **Audioguía** combina tu ubicación GPS con la brújula del teléfono para saber **dónde estás y hacia qué monumento estás mirando** en cada momento.

### ¿Qué problema resuelve?
- Te cuenta la historia de monumentos, museos, plazas y miradores mientras paseas, incluso con el teléfono en el bolsillo y auriculares puestos.
- Funciona **sin necesidad de conexión a internet** cuando descargas previamente tus mapas y lugares.
- Te permite crear tus propios itinerarios de viaje, planificar rutas optimizadas a pie o en coche y comprobar antes de salir si habrá lluvia, cortes de tráfico, cierres por festivo o dónde aparcar.
- Protege tu privacidad al máximo: no necesitas crear ninguna cuenta y todos tus lugares y rutas se guardan únicamente en tu dispositivo.

### Requisitos de Android
- **Sistema operativo:** Android 8.0 (Oreo) o superior.
- **Sensores recomendados:** GPS y brújula digital (magnetómetro) para disfrutar del **Radar** y la **Cámara AR** con orientación precisa.
- **Almacenamiento:** Espacio libre suficiente si deseas descargar mapas para usar sin cobertura.

### Permisos explicados de forma sencilla

| Permiso | ¿Para qué se usa? | ¿Es obligatorio? |
| :--- | :--- | :--- |
| **Ubicación precisa y aproximada** | Centrar el mapa en tu posición, calcular la distancia a los monumentos y activar la narración cuando te acercas. Tus coordenadas nunca salen del teléfono. | Sí, para explorar y guiarte |
| **Notificaciones** | Mostrar los controles de reproducción de audio y el progreso cuando descargas un mapa en segundo plano. | Recomendado |
| **Cámara** | Superponer etiquetas informativas sobre la imagen real en la pestaña **Cámara AR**. No guarda ni envía fotos. | Opcional |
| **Internet y estado de red** | Consultar enciclopedias libres, descargar mapas para uso sin conexión y obtener avisos del asistente de viaje. | Solo cuando buscas o descargas |
| **Servicios en segundo plano** | Seguir escuchando la audioguía con la pantalla apagada y evitar que la descarga de mapas se interrumpa. | Automático al activarlo |

> [!NOTE]
> **Privacidad por diseño:** Audioguía no utiliza cuentas de usuario, no muestra publicidad ni rastrea tus desplazamientos. Todo se procesa directamente en tu dispositivo.

---

## 2. Primeros Pasos

### Instalación y configuración inicial
1. **Abre la aplicación:** Tras instalar **Audioguía**, ábrela desde el icono de tu pantalla de inicio.
2. **Concede el permiso de ubicación:** Cuando el sistema te lo pida, selecciona **Mientras la app está en uso** para que el mapa pueda situarte.
3. **Empieza gratis sin configuraciones complejas:** Por defecto, la aplicación viene lista en modo gratuito (**Sin clave**), utilizando información de enciclopedias libres y la voz integrada de tu teléfono.
4. **Elige tu idioma (opcional):** Si deseas cambiar el idioma de la interfaz y de la voz, ve a la pestaña **Ajustes** → **Idioma** y elige entre **Idioma del Sistema**, **Español** o **English**.

> [!TIP]
> Si quieres guiones narrados con distintos estilos (turístico, rápido, histórico o infantil) o voces de estudio aún más naturales, puedes añadir tu propia clave de acceso de inteligencia artificial más adelante en **Ajustes** → **IA y Motor**.

### Recorrido por la pantalla principal

![Pantalla principal Mapa de Audioguía](assets/manual_01_mapa.png)

#### Barra superior (siempre visible)

| N.º | Icono | Nombre | Para qué sirve |
| :---: | :---: | :--- | :--- |
| **1** | ![Segundo Plano](assets/icons/ic_headphones_bg.svg) | **Segundo Plano Auriculares** | Activa o desactiva la escucha con la pantalla apagada. Cuando está verde, puedes guardar el móvil en el bolsillo. |
| **2** | ![Sugerencias](assets/icons/ic_proactive_lightbulb.svg) | **Sugerencias proactivas** | Activa o silencia los avisos automáticos cuando pasas frente a un monumento interesante. |
| **3** | ![Auto](assets/icons/ic_autoplay.svg) | **Auto** | Si está activo, la audioguía comienza a reproducirse automáticamente al acercarte a menos de 25 metros de un lugar. |
| **4** | ![Ayuda](assets/icons/ic_help.svg) | **Manual de Usuario** | Abre esta guía de ayuda directamente dentro de la aplicación en cualquier momento. |

#### Controles del mapa y barra inferior

| N.º | Icono | Nombre | Para qué sirve |
| :---: | :---: | :--- | :--- |
| **5** | — | **Filtros de categoría** | Filtra los puntos del mapa por **Todos**, **📸 Turismo**, **🏰 Histórico**, **🏛️ Servicios** o **⛲ Plazas**. |
| **6** | ![Capas](assets/icons/ic_layers.svg) ![Buscar](assets/icons/ic_search.svg) ![Offline](assets/icons/ic_offline_download.svg) | **Botones laterales** | Cambia el estilo de mapa (**Capas de mapa**), busca lugares por nombre (**Buscar lugares en el mapa**) o descarga la zona visible (**Guardar mapa**). |
| **7** | ![Tour](assets/icons/ic_navigation_tour.svg) | **Iniciar recorrido** | Calcula un **Tour Guiado** paso a paso con los lugares visibles actualmente en pantalla. |

#### Barra de navegación inferior

| Icono | Pestaña | Qué encontrarás dentro |
| :---: | :--- | :--- |
| ![Mapa](assets/icons/ic_tab_map.svg) | **Mapa** | Mapa interactivo, búsqueda de sitios, descarga sin conexión y navegación guiada. |
| ![Radar](assets/icons/ic_tab_radar.svg) | **Radar** | Brújula visual de 360° para localizar monumentos alrededor de ti. |
| ![Cámara AR](assets/icons/ic_tab_ar.svg) | **Cámara AR** | Realidad aumentada sobre la cámara en vivo con distancia y ángulo hacia cada monumento. |
| ![Lugares](assets/icons/ic_tab_places.svg) | **Lugares** | Tus **Itinerarios** y carpetas guardadas, edición de guiones y copias de seguridad. |
| ![Ajustes](assets/icons/ic_tab_settings.svg) | **Ajustes** | Idioma, tema visual, mapas descargados, asistente de viaje, historial y privacidad. |

---

## 3. Guía por Funcionalidades y Flujos Principales

### Flujo 1: Explorar el Mapa y descubrir monumentos

```mermaid
flowchart LR
    A["Abrir pestaña Mapa"] --> B["Mover o acercar a una zona"]
    B --> C["Tocar 'Descubrir lugares en esta zona'"]
    C --> D["Filtrar por categoría o tocar un grupo"]
    D --> E["Tocar un monumento para escuchar o guardar"]
```

**Objetivo:** Encontrar puntos de interés turístico en cualquier ciudad o ruta natural.

1. Abre la pestaña **Mapa** ![Mapa](assets/icons/ic_tab_map.svg).
2. Desplaza el mapa hacia la zona que quieres visitar o toca el botón de centrar para ir a tu ubicación actual.
3. Toca la píldora superior **Descubrir lugares en esta zona** (si el mapa está muy alejado, acércalo un poco primero).
4. Usa los chips superiores (**Todos**, **📸 Turismo**, **🏰 Histórico**, **🏛️ Servicios**, **⛲ Plazas**) para quedarte solo con lo que te interesa.
5. Si ves un círculo negro con un número (un grupo de lugares), tócalo para que el mapa se acerque automáticamente y muestre cada monumento por separado.
6. Toca cualquier marcador para abrir su ficha o escuchar su historia. Si quieres cambiar el aspecto del mapa, toca el botón **Capas de mapa** ![Capas](assets/icons/ic_layers.svg) y elige entre **Callejero (OSM)**, **Satélite Mundial**, **Satélite Híbrido (IGN)**, **Satélite Puro (IGN)**, **Topográfico (IGN)** o **Topográfico Mundial**.

**Resultado esperado:** Verás los monumentos de la zona en el mapa, podrás consultar su ficha cultural y guardarlos en tus **Lugares** con un toque en **Guardar Lugar (Voz Offline)**.

---

### Flujo 2: Usar el Radar 360° y la Cámara AR

![Radar 360 y Cámara AR](assets/manual_02_radar_ar.png)

**Objetivo:** Identificar exactamente qué monumento tienes delante mientras caminas.

1. Selecciona la pestaña **Radar** ![Radar](assets/icons/ic_tab_radar.svg) en la barra inferior.
2. Gira lentamente sobre ti mismo sosteniendo el teléfono en horizontal o ligeramente inclinado: el cono frontal `[1]` indica hacia dónde apuntas y los puntos muestran la distancia exacta.
3. Para verlo sobre el mundo real, cambia a la pestaña **Cámara AR** ![Cámara AR](assets/icons/ic_tab_ar.svg) y concede el permiso de cámara si es la primera vez.
4. Apunta con la cámara hacia un edificio o plaza `[2]`: aparecerá una tarjeta flotante indicando su nombre y ángulo (por ejemplo, *«A 85m · Frente a ti (12°)»*).
5. Toca la tarjeta o el botón **Escuchar** para iniciar la narración.

**Resultado esperado:** Identificarás monumentos sin tener que leer el mapa calle por calle.

---

### Flujo 3: Guardar lugares, organizar Itinerarios y Enriquecer fichas

![Gestión de Lugares e Itinerarios](assets/manual_03_lugares_anadir.png)

**Objetivo:** Crear tus propias colecciones de viaje y completar sus textos y fotos automáticamente.

1. **Añadir un lugar nuevo:**
   - Desde la pestaña **Mapa**, mantén pulsado el dedo sobre cualquier punto o edificio para que **Audioguía** lo identifique automáticamente y abra el formulario **Añadir lugar de interés**.
   - También puedes ir a la pestaña **Lugares** ![Lugares](assets/icons/ic_tab_places.svg) y tocar **+ Añadir lugar** ![Añadir](assets/icons/ic_add_place.svg).
   - Elige entre **Buscar en Wikipedia** (autocompleta nombre, foto y descripción) o **Introducción Manual**.
2. **Organizar en carpetas (Itinerarios):**
   - Toca el chip **+ Nueva** `[1]` en la parte superior de **Lugares** para crear una carpeta (por ejemplo, *«Ruta Segovia»* o *«Viaje a París»*).
   - Usa el icono del ojo en cualquier lugar o carpeta si quieres ocultarlo temporalmente del mapa y del radar sin borrarlo.
3. **Completar información automáticamente (`Enriquecer`):**
   - Toca **✨ Enriquecer** `[5]` en la parte inferior de **Lugares**.
   - Selecciona el itinerario y decide si quieres completar **Solo lugares incompletos** o **Reemplazar contenido existente**.
   - Pulsa **Enriquecer** para descargar fotografías y redactar guiones en bloque.

**Resultado esperado:** Tendrás tus viajes ordenados por carpetas con fotografías, guiones listos para escuchar y control total de visibilidad.

---

### Flujo 4: Escuchar audioguías (Manual, Auto y Segundo Plano)

**Objetivo:** Disfrutar de las explicaciones por voz mientras paseas con comodidad.

1. **Escucha manual:** Toca **🎧 Escuchar** `[4]` en cualquier tarjeta de **Lugares** o sobre un marcador del **Mapa**. Aparecerá el reproductor inferior con controles de **Pausar**, **Reanudar** y **Detener**.
2. **Modo manos libres (`Auto`):** Asegúrate de que el botón **Auto** de la barra superior no está tachado. Al acercarte a menos de 25 metros de un monumento guardado, la audioguía empezará a sonar sola.
3. **Con la pantalla apagada:** Activa el icono de auriculares **Segundo Plano Auriculares** ![Segundo Plano](assets/icons/ic_headphones_bg.svg) en la barra superior. Podrás bloquear el teléfono y recibir **Sugerencias proactivas** ![Sugerencias](assets/icons/ic_proactive_lightbulb.svg) y narraciones por tus auriculares.

> [!IMPORTANT]
> Para evitar que el sistema detenga la voz al bloquear el teléfono, acepta el permiso de notificaciones cuando actives el modo **Segundo Plano Auriculares**.

---

### Flujo 5: Iniciar un Tour Guiado paso a paso

![Navegación Guiada y Reproducción](assets/manual_04_reproduccion_tour.png)

```mermaid
flowchart TD
    A["Elegir carpeta en Lugares o encuadre en Mapa"] --> B["Tocar 'Iniciar Tour Guiado'"]
    B --> C{"Elegir orden"}
    C -->|"Recorrido Optimizado"| D["Calcula la ruta más corta"]
    C -->|"Orden Secuencial"| E["Mantiene el orden de tu lista"]
    D --> F["Seguir panel superior de giros"]
    E --> F
    F --> G["Al llegar a cada parada suena la audioguía"]
```

**Objetivo:** Recorrer varios monumentos siguiendo indicaciones de giro por voz hasta completar tu ruta.

1. En **Lugares**, toca **▶ Tour** `[3]` en la cabecera de tu itinerario (o usa el botón morado de recorrido ![Tour](assets/icons/ic_navigation_tour.svg) en el **Mapa** para los lugares visibles).
2. Elige entre **🚀 Recorrido Optimizado (Recomendado)** (ordena las paradas para caminar lo menos posible) o **🔢 Orden Secuencial Original**.
3. Pulsa **Comenzar Recorrido**.
4. Sigue el panel oscuro superior `[1]` que te indicará la distancia al próximo giro, la parada actual y te permitirá **Saltar parada** o **Finalizar** en cualquier momento.
5. Si tienes activado **Auto**, al llegar a cada parada se reproducirá su audioguía `[2]` automáticamente.

**Resultado esperado:** Completarás todo tu itinerario sin perderte, con recálculo automático si te desvías de la calle prevista.

---

### Flujo 6: Mapas Offline y Asistente Preventivo de Viajes

![Asistente Preventivo de Viajes](assets/manual_06_informe_viaje.png)

#### Descargar mapas para usar sin internet
1. En el **Mapa**, encuadra la ciudad o comarca que vas a visitar y toca el botón **Descargar mapa** ![Offline](assets/icons/ic_offline_download.svg).
2. Pon un nombre a la zona (por ejemplo, *«Mérida Centro»*), elige el nivel de detalle (**Ciudad** o **Campo**) y marca **Lugares de interés y audioguías** si quieres llevar también sus fichas culturales.
3. Pulsa **Guardar**. También puedes descargar de una sola vez la zona que cubre todos tus lugares desde **Ajustes** → **Mapas Offline**.

#### Comprobar incidencias antes de viajar (`Informe de Viaje`)
1. Activa la función en **Ajustes** → **Asistente Viaje** → **Activar Asistente Preventivo de Viajes**.
2. En **Lugares**, asigna una fecha a tu itinerario o a un monumento con **📅 Fecha del viaje**.
3. Toca **🛡️ Informe** `[2]` en la carpeta del itinerario.
4. Revisa en un único panel `[1]` la **Meteorología**, el **Tráfico**, los **Horarios y Cierres**, los **Aparcamientos** cercanos y las noticias de **Última Hora**, o pulsa **🔊 Escuchar resumen** `[2]` para oírlo.

---

## 4. Ajustes, Personalización y Gestión de Datos

![Pantalla de Ajustes](assets/manual_05_ajustes.png)

En la pestaña **Ajustes** ![Ajustes](assets/icons/ic_tab_settings.svg) dispones de pestañas deslizables en la parte superior `[1]` y acceso directo al **Manual de Usuario** `[2]`:

- **IA y Motor `[3]`:** Elige entre el modo gratuito **Sin clave**, **Google Gemini**, **OpenAI (ChatGPT)** o un proveedor **Personalizado**. Pulsa **Probar conexión** tras introducir tu clave para verificar que funciona.
- **Navegación:** Cambia entre **A pie** y **En coche**, activa o desactiva el **Recálculo Automático por Desvío**, ajusta la **Sensibilidad de desvío** (30 m, 45 m o 60 m) y activa las **Instrucciones de Giro por Voz**.
- **Mapas Offline:** Consulta el espacio ocupado, pausa o reanuda descargas, actualiza mapas antiguos o elimínalos para liberar memoria.
- **Asistente Viaje:** Elige entre comprobación **Manual instantáneo** o **Automático programado y manual** (con aviso 1 o varios días antes).
- **Pantalla:** Selecciona el tema visual (**Automático (Día/Noche)**, **Tema Claro (Fijo)** o **Tema Oscuro (Fijo)**), activa la **Pantalla Completa (Modo Inmersivo)** o **Pantalla siempre encendida** para que no se apague mientras caminas.
- **Idioma:** Cambia entre **Idioma del Sistema**, **Español** o **English**.
- **Registro:** Consulta el historial de acciones locales realizadas en la app y bórralo cuando quieras con **Limpiar registro**.
- **Privacidad y Legal:** Revisa en detalle la política de almacenamiento local y permisos.

### Copias de seguridad, exportación y borrado de datos
1. **Exportar:** En la pestaña **Lugares**, abre las opciones de exportación para guardar un archivo de copia completa de **Audioguía** (conserva radios y guiones), un archivo **KML** (compatible con Google Earth y otros visores) o compartirlo directamente por WhatsApp, correo o Drive.
2. **Importar:** Selecciona un archivo guardado y elige entre **Fusionar con lugares existentes** (recomendado, conserva los tuyos y añade los nuevos) o **Reemplazar toda la colección**.
3. **Borrar todos tus datos:** Al almacenarse todo en tu teléfono sin servidores externos, puedes borrar toda tu información en cualquier momento desde **Ajustes de Android** → **Aplicaciones** → **Audioguía** → **Almacenamiento** → **Borrar datos**, o desinstalando la app.

### Audioguía Tour Pro
Puedes desbloquear **Audioguía Tour Pro** mediante un **pago único de por vida** (sin cuotas mensuales ni suscripciones) para disfrutar de Cámara AR ilimitada, capas cartográficas HD, descargas sin conexión ilimitadas, modo IA y marcadores ilimitados. Si cambias de móvil, usa **Restaurar compra anterior** con la misma cuenta de Google Play.

---

## 5. Preguntas Frecuentes (FAQ) y Solución de Problemas

<details>
<summary><strong>1. El mapa no me ubica o muestra un aviso de permiso</strong></summary>

- **Causa probable:** El permiso de ubicación está denegado o el GPS del teléfono está apagado.
- **Solución:** Toca el aviso amarillo del mapa o ve a **Ajustes de Android** → **Aplicaciones** → **Audioguía** → **Permisos** → **Ubicación** y elige **Permitir solo mientras se usa la app**. Activa también la Ubicación del teléfono en los ajustes rápidos.

</details>

<details>
<summary><strong>2. El Radar o la Cámara AR apuntan hacia un lado incorrecto</strong></summary>

- **Causa probable:** La brújula del teléfono está descalibrada o hay interferencias magnéticas (fundas con imán).
- **Solución:** Haz un movimiento amplio en forma de **8** en el aire con el teléfono durante 5 segundos. Si usas una funda magnética, retírala para comprobar si mejora la precisión.

</details>

<details>
<summary><strong>3. No se escucha la voz al pulsar "Escuchar" o en el modo Auto</strong></summary>

- **Causa probable:** El volumen multimedia del teléfono está bajo o el motor de voz del sistema no tiene descargado el idioma.
- **Solución:** Sube el volumen **Multimedia** (no el de llamada). Si sigue sin sonar, ve a los **Ajustes de Android** → **Idioma e introducción de texto** → **Salida de texto a voz** y comprueba que tienes descargada la voz en español (o inglés).

</details>

<details>
<summary><strong>4. La audioguía se corta cuando apago la pantalla</strong></summary>

- **Causa probable:** No has activado el modo en segundo plano o Android está restringiendo la batería de la app.
- **Solución:** Toca el icono de auriculares ![Segundo Plano](assets/icons/ic_headphones_bg.svg) en la barra superior hasta que se ponga verde. Si el problema continúa, configura la batería de **Audioguía** en **Sin restricciones** en los ajustes de Android.

</details>

<details>
<summary><strong>5. Voy a viajar sin cobertura móvil, ¿qué debo preparar antes?</strong></summary>

- **Solución:** Con conexión Wi-Fi en casa:
  1. Guarda y enriquece todos tus lugares en **Lugares**.
  2. Descarga la zona en **Mapa** → **Descargar mapa** ![Offline](assets/icons/ic_offline_download.svg) marcando la opción **Lugares de interés y audioguías**.
  3. Comprueba en **Ajustes** → **Mapas Offline** que la descarga aparece completada al 100 %.

</details>

<details>
<summary><strong>6. El botón "Probar conexión" en Ajustes de IA da error</strong></summary>

- **Causa probable:** La clave introducida tiene espacios al principio o al final, ha caducado o no tiene saldo en el proveedor elegido.
- **Solución:** Pega la clave de nuevo usando el botón **Pegar** sin espacios extra. Si prefieres no usar ninguna clave, selecciona **Sin clave** para seguir disfrutando de la app gratis.

</details>

---

> [!NOTE]
> **Nota sobre las capturas de pantalla:** Las imágenes incluidas en `docs/assets/` son maquetas visuales de alta fidelidad generadas a partir de los colores, tipografía, iconos y textos reales de la aplicación. Si deseas sustituirlas por capturas en vivo desde un dispositivo físico conectado por USB, toma las capturas en formato PNG con el mismo nombre (`manual_01_mapa.png` a `manual_06_informe_viaje.png`) y colócalas tanto en `docs/assets/` como en `app/src/main/res/drawable-nodpi/`.
