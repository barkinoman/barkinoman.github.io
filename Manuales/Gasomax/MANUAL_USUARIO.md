<p align="center">
  <img src="assets/feature_graphic_1024x500.png" alt="Banner oficial de GasoMax" width="100%" />
</p>

<h1 align="center">Manual de Usuario de GasoMax</h1>

<p align="center">
  <img src="assets/app_icon_512x512.png" alt="Icono oficial de GasoMax" width="96" />
</p>

<p align="center">
  <strong>Precios de carburantes en tiempo real y puntos de recarga eléctrica en España</strong><br />
  Guía práctica paso a paso para ahorrar en cada repostaje y conducir con tu copiloto por voz.
</p>

---

## Índice

1. [Bienvenida, propósito y requisitos](#1-bienvenida-propósito-y-requisitos)
2. [Primeros pasos y recorrido por la pantalla principal](#2-primeros-pasos-y-recorrido-por-la-pantalla-principal)
3. [Guía por funcionalidades y flujos principales](#3-guía-por-funcionalidades-y-flujos-principales)
   - [3.1. Comparar precios con el semáforo inteligente](#31-comparar-precios-con-el-semáforo-inteligente)
   - [3.2. Explorar el mapa interactivo y el deslizador de precios](#32-explorar-el-mapa-interactivo-y-el-deslizador-de-precios)
   - [3.3. Planificar un viaje con el Planificador de Rutas](#33-planificar-un-viaje-con-el-planificador-de-rutas)
   - [3.4. Ficha de estación, Favoritas, Copiloto por Voz y Monitor de Precio](#34-ficha-de-estación-favoritas-copiloto-por-voz-y-monitor-de-precio)
   - [3.5. Localizar puntos de recarga eléctrica (⚡ Cargadores EV)](#35-localizar-puntos-de-recarga-eléctrica--cargadores-ev)
   - [3.6. Consultar los planes de descuento oficiales](#36-consultar-los-planes-de-descuento-oficiales)
4. [Ajustes, personalización y gestión de datos](#4-ajustes-personalización-y-gestión-de-datos)
5. [Preguntas frecuentes (FAQ) y solución de problemas](#5-preguntas-frecuentes-faq-y-solución-de-problemas)
6. [Nota sobre las capturas de este manual](#6-nota-sobre-las-capturas-de-este-manual)

---

## 1. Bienvenida, propósito y requisitos

**GasoMax** te ayuda a encontrar las gasolineras más baratas y los puntos de recarga eléctrica más cercanos en toda España. Los precios mostrados proceden directamente del portal oficial del **Ministerio para la Transición Ecológica y el Reto Demográfico (MITECO)**, lo que te permite comparar importes oficiales actualizados antes de salir de casa o durante un viaje.

> [!NOTE]
> GasoMax es una aplicación independiente. Los precios son remitidos por las propias estaciones de servicio al Ministerio por obligación legal (Orden ITC/2308/2007).

### ¿Qué necesitas para usar GasoMax?

- **Sistema operativo:** Teléfono o tableta con **Android 7.0 o superior**.
- **Conexión a Internet:** Necesaria para descargar los precios oficiales actualizados, ver el mapa y calcular rutas de viaje.
- **Almacenamiento ligero:** La aplicación guarda una copia local de los últimos precios para abrirse al instante.

### Permisos que solicita la aplicación (explicados de forma sencilla)

| Permiso | ¿Para qué se usa? | ¿Es obligatorio? |
| :--- | :--- | :--- |
| **Ubicación (GPS)** | Para mostrarte las gasolineras ordenadas desde tu posición actual, centrar el mapa con **Mi Ubicación** y avisarte por voz al acercarte conduciendo. | Recomendado. Si lo rechazas, la app usará Madrid como punto de partida y podrás buscar cualquier ciudad manualmente. |
| **Notificaciones** | Para enviarte avisos cuando baje el precio de una gasolinera que estés vigilando y mostrar el indicador de **Copiloto** en marcha. | Opcional (necesario en Android 13 o superior si quieres recibir alertas). |
| **Funcionamiento en segundo plano** | Permite que el **Copiloto por Voz** te avise por el altavoz o el Bluetooth del coche incluso con la pantalla apagada. | Solo se activa si enciendes alertas de proximidad por voz. |
| **Compras en Google Play** | Sirve únicamente para desbloquear **GasoMax PRO** de forma segura desde tu cuenta de Google Play. | Opcional. |

---

## 2. Primeros pasos y recorrido por la pantalla principal

### Instalación y primer arranque

1. Descarga e instala **GasoMax** en tu dispositivo Android.
2. Al abrirla por primera vez verás el **Tour de Bienvenida** con 5 tarjetas rápidas que resumen las funciones principales. Puedes deslizarlas con el dedo o pulsar **Saltar** en cualquier momento.
3. Acepta el permiso de **Ubicación** para que la lista se ordene automáticamente desde donde estás.
4. Si quieres recibir alertas de bajada de precio, acepta también el permiso de **Notificaciones**.

```mermaid
flowchart LR
    A["Abrir GasoMax"] --> B["Tour de Bienvenida (opcional)"]
    B --> C{"¿Concedes permiso de Ubicación?"}
    C -- "Sí" --> D["Lista y mapa centrados en tu posición"]
    C -- "No" --> E["Inicio en Madrid + búsqueda manual por ciudad o C.P."]
    D --> F["Comparar precios y ahorrar"]
    E --> F
```

### Recorrido por la pantalla principal

<p align="center">
  <img src="assets/manual_01_inicio.png" alt="Pantalla principal de GasoMax en vista Lista con elementos numerados" width="320" />
</p>

| N.º | Icono / Elemento | Nombre en la app | Qué hace |
| :---: | :---: | :--- | :--- |
| **1** | <img src="assets/icons/ic_help.svg" width="22" alt="Ayuda" /> | **Manual de Usuario (`?`)** | Abre esta guía completa integrada dentro de la aplicación. |
| **—** | <img src="assets/icons/ic_settings.svg" width="22" alt="Configuración" /> | **Configuración** | Abre los ajustes de pantalla, marcas visibles, voz, descuentos y privacidad. |
| **—** | <img src="assets/icons/ic_favorite.svg" width="22" alt="Favoritas" /> | **Estaciones favoritas** | Muestra tus gasolineras guardadas con corazón para acceder rápido a ellas. |
| **—** | <img src="assets/icons/ic_notifications.svg" width="22" alt="Monitorizadas" /> | **Gasolineras monitorizadas** | Lista las estaciones en las que vigilas bajadas de precio. |
| **—** | <img src="assets/icons/ic_refresh.svg" width="22" alt="Recargar" /> | **Recargar precios** | Descarga al instante la última actualización oficial de precios. |
| **2** | <img src="assets/icons/ic_gps.svg" width="22" alt="Mi Ubicación" /> | **Buscador y Mi Ubicación** | Permite escribir una ciudad, municipio o código postal, o volver a tu GPS. |
| **3** | <img src="assets/icons/ic_ev_bolt.svg" width="22" alt="Cargadores EV" /> | **Selector de carburante y EV** | Cambia entre **G95**, **Diésel**, **G98**, **Diésel+**, **GLP**, **GNC**, **AdBlue** o **⚡ Cargadores EV**. |
| **4** | — | **Ordenación y filtros** | Ordena por **Más barata** o **Más cercana**, o filtra por **24 Horas** y **Favoritas**. |
| **5** | — | **Tarjeta de gasolinera** | Muestra marca, dirección, distancia, botones ❤️ y 🔔, y el precio con color de semáforo. |
| **6** | — | **Botón Ver Mapa / Ver Lista** | Cambia con un toque entre el listado rápido y el mapa interactivo. |

> [!TIP]
> Si la lista es muy larga, arrastra el dedo por la barra lateral derecha para desplazarte rápidamente mientras ves una burbuja con el precio y el municipio.

---

## 3. Guía por funcionalidades y flujos principales

### 3.1. Comparar precios con el semáforo inteligente

**Objetivo:** Identificar de un vistazo qué gasolineras ofrecen el mejor precio en tu zona.

1. En la parte superior, selecciona tu carburante habitual (por ejemplo, **G95** o **Diésel**).
2. Elige cómo quieres ordenar los resultados:
   - **Más barata:** ideal para ahorrar al máximo llenando el depósito.
   - **Más cercana:** útil si vas con poca autonomía y necesitas repostar cuanto antes.
3. Observa el color del distintivo de precio en cada tarjeta:
   - 🟢 **Verde (Más Económica):** estaciones situadas en el tramo más barato de la zona.
   - 🟠 **Naranja (Precio Medio):** estaciones dentro de la media del mercado local.
   - 🔴 **Rojo (Más Elevado):** estaciones con las tarifas más altas de la comparativa actual.

**Resultado esperado:** En segundos localizarás las opciones verdes más rentables sin tener que hacer cálculos ni abrir fichas una por una.

---

### 3.2. Explorar el mapa interactivo y el deslizador de precios

**Objetivo:** Ver la ubicación exacta de las estaciones en el mapa y ocultar las más caras en tiempo real.

<p align="center">
  <img src="assets/manual_02_mapa_slider.png" alt="Mapa interactivo de GasoMax con deslizador de precios y botones flotantes" width="320" />
</p>

1. Pulsa el botón flotante **Ver Mapa** en la esquina inferior derecha.
2. Si quieres ganar más espacio de mapa, toca el botón **Filtros** (**1**) para ocultar o mostrar la barra superior de búsqueda.
3. Desplaza el mapa con el dedo o haz zoom sobre cualquier barrio o carretera: los marcadores (**2**) se cargan automáticamente y el semáforo de colores se recalcula solo entre las estaciones visibles en tu pantalla.
4. Arrastra el **Deslizador de Precios** (**3**) situado abajo a la izquierda:
   - Hacia **🟢 Baratas**: oculta las estaciones medias y caras para dejar solo las más económicas.
   - Hacia **Todas 🔴**: vuelve a mostrar todas las gasolineras del encuadre.
5. Si te has desplazado lejos, pulsa el botón circular **Mi Ubicación** (**4** abajo) para volver suavemente a tu posición actual.

**Resultado esperado:** Un mapa despejado donde solo ves los surtidores que encajan con tu presupuesto y tu ruta.

---

### 3.3. Planificar un viaje con el Planificador de Rutas

**Objetivo:** Encontrar las gasolineras más baratas a lo largo de un trayecto sin desviarte de la autovía.

<p align="center">
  <img src="assets/manual_03_ruta.png" alt="Planificador de rutas en carretera de GasoMax" width="320" />
</p>

```mermaid
flowchart TD
    A["Pulsar botón de Ruta en el mapa"] --> B["Elegir Origen (tu GPS o ciudad) y Destino"]
    B --> C["Ajustar desvío máximo (ej. 3 km) y opción Evitar peajes"]
    C --> D["Pulsar Calcular Ruta"]
    D --> E["Mapa muestra línea azul (A → B) y solo estaciones del corredor"]
```

1. En la vista de **Mapa**, pulsa el botón circular de **Ruta** (<img src="assets/icons/ic_route.svg" width="18" alt="Ruta" />).
2. Indica tu **Origen** (puedes usar tu ubicación actual o escribir una ciudad) y tu **Destino** (por ejemplo, *Madrid* → *Valencia*).
3. Ajusta el **desvío máximo** permitido (por defecto **3,0 km**) y activa **Evitar peajes** si prefieres carreteras gratuitas.
4. Pulsa para calcular la ruta. Verás la línea azul desde **A** (**2**) hasta **B**, el resumen superior (**1**) con kilómetros, tiempo estimado y número de estaciones en ruta, y los marcadores (**3**) filtrados únicamente dentro de tu corredor.
5. En la parte inferior (**4**) puedes revisar o modificar los parámetros del trayecto, o cerrar la ruta con la **X** del banner superior para volver a la exploración libre.

**Resultado esperado:** Ahorras en viajes largos eligiendo con antelación el surtidor más económico que te pilla de paso.

> [!IMPORTANT]
> Mientras hay una ruta activa, el mapa bloquea las gasolineras ajenas al trayecto para que no te distraigas al hacer zoom o mover la vista.

---

### 3.4. Ficha de estación, Favoritas, Copiloto por Voz y Monitor de Precio

**Objetivo:** Consultar todos los detalles de una estación, abrir el navegador GPS, guardar favoritas o activar avisos automáticos.

<p align="center">
  <img src="assets/manual_04_detalle_alertas.png" alt="Ficha de gasolinera con precios, alertas y descuentos" width="320" />
</p>

1. Toca cualquier tarjeta de la lista o marcador del mapa para abrir su ficha completa.
2. En la parte superior derecha (**1**) tienes dos accesos independientes:
   - **Corazón (❤️):** guarda la gasolinera en **Estaciones favoritas**.
   - **Campana (🔔):** activa el **Copiloto por Voz** solo para esa estación.
3. Revisa los precios de todos los carburantes disponibles (**2**) y el horario de apertura.
4. Pulsa **Cómo llegar** (**3**) para abrir tu navegador GPS habitual (Google Maps, Waze u otros) con el destino ya cargado.
5. Pulsa **Monitorizar precio** (**4**) para fijar un importe objetivo (por ejemplo, *"Avisarme si baja de 1,42 €/L"*) y la frecuencia de revisión; recibirás una notificación si el precio desciende.
6. Si eres usuario **GasoMax PRO**, activa los avisos por voz (**5**) para escuchar una locución por el altavoz o Bluetooth del coche cuando te acerques a **2 km**, **1 km**, **500 m** y **200 m**, incluso con la pantalla apagada. Puedes comprobar cómo suena pulsando **Probar alerta sonora**.

**Resultado esperado:** Llegas directo al surtidor elegido o recibes avisos automáticos cuando te acercas conduciendo o cuando baja el combustible.

> [!WARNING]
> Por tu seguridad, configura tus rutas y alertas antes de iniciar la marcha. El Copiloto por Voz funciona en modo manos libres con la pantalla bloqueada.

---

### 3.5. Localizar puntos de recarga eléctrica (⚡ Cargadores EV)

**Objetivo:** Encontrar cargadores para vehículo eléctrico y consultar su potencia en kW.

1. En la barra horizontal de carburantes, toca el chip **⚡ Cargadores EV** (<img src="assets/icons/ic_ev_bolt.svg" width="18" alt="Cargadores EV" />).
2. Tanto en la **Lista** como en el **Mapa** aparecerán las estaciones de recarga eléctrica con su potencia (por ejemplo, *150 kW* o *300 kW*) y su operador (Iberdrola, Endesa X Way, Repsol, Tesla Supercharger, Zunder, Ionity, Wenea, etc.).
3. Toca cualquier cargador para ver su dirección, número de tomas disponibles y pulsar **Cómo llegar**.

**Resultado esperado:** Localizas puntos de carga rápida o ultrarrápida compatibles con tu trayecto.

---

### 3.6. Consultar los planes de descuento oficiales

**Objetivo:** Aprovechar promociones de fidelización vigentes al repostar.

1. Al abrir la ficha de cualquier gasolinera, desplázate hasta el bloque **Planes de descuento oficiales** para ver automáticamente las promociones aplicables a esa marca (por ejemplo, *Repsol Waylet*, *Cepsa Gow*, *Galp*, *bp*, etc.).
2. Si quieres explorar el catálogo completo de todas las marcas, entra en **Configuración** → pestaña **Descuentos** → **Planes de descuento oficiales**.
3. Pulsa **Actualizar catálogo de descuentos oficiales** siempre que quieras asegurarte de tener las últimas promociones publicadas.

**Resultado esperado:** Conoces antes de pagar qué aplicaciones o tarjetas de fidelización te ofrecen ahorro adicional sobre el precio del monolito.

---

## 4. Ajustes, personalización y gestión de datos

<p align="center">
  <img src="assets/manual_05_ajustes.png" alt="Pantalla de Configuración de GasoMax con sus cinco pestañas" width="320" />
</p>

Accede desde el icono de rueda dentada (<img src="assets/icons/ic_settings.svg" width="18" alt="Configuración" />) en la barra superior. La pantalla se divide en **5 pestañas**:

- **General:**
  - **Hazte GasoMax PRO** (**1**): Pago único para toda la vida (sin suscripciones) que elimina los anuncios, desbloquea el **Copiloto por Voz** con pantalla apagada y permite vigilar gasolineras sin límite.
  - **Modo Pantalla Completa** (**2**): Oculta las barras del sistema para aprovechar el 100 % de la pantalla al conducir. Desliza desde el borde si necesitas ver la hora o notificaciones.
  - **Cambio automático día/noche** (**3**): Por defecto está desactivado para mantener el tema corporativo verde fijo las 24 horas y evitar que el móvil altere los colores de la app. Actívalo si prefieres que siga el modo oscuro de tu teléfono.
  - **Visibilidad por Operador / Marca** (**4**): Oculta las marcas en las que no sueles repostar. Incluye el chip **Otras marcas** para mostrar u ocultar de golpe gasolineras independientes y cooperativas, y el botón **Mostrar todos** para restaurarlas.
  - **Manual de Usuario Completo** (**5**): Acceso directo a la guía nativa paso a paso dentro de la app.
- **Alertas:**
  - Activa o desactiva los **Avisos por voz y sonido**, elige exactamente qué distancias quieres escuchar (**200 m**, **500 m**, **1 km**, **2 km**) y prueba la locución con **Probar locución de aviso por voz**.
- **Descuentos:**
  - Consulta y actualiza el catálogo oficial de promociones por operador.
- **Ayuda y Guía:**
  - Permite volver a abrir el **Tour Interactivo de Bienvenida**, consultar el semáforo de precios con un deslizador de prueba y leer las preguntas frecuentes.
- **Info y Legal (Privacidad y borrado de datos):**
  - Consulta la **Política de Privacidad y RGPD**, cambia tus **Opciones de Privacidad y Anuncios (RGPD)** y revisa la **Información oficial MITECO y Precios**.
  - **Vaciar Caché Local de Precios MITECO:** borra los precios guardados temporalmente y fuerza una descarga limpia.
  - **Eliminar Todos los Datos Locales:** borra tus favoritas, alertas guardadas y caché local para dejar la aplicación como recién instalada.

---

## 5. Preguntas frecuentes (FAQ) y solución de problemas

### Preguntas frecuentes

- **¿Por qué el precio del surtidor puede diferir de la app?**  
  Por ley (Orden ITC/2308/2007), las estaciones deben comunicar sus cambios de precio al Ministerio en un plazo máximo de pocas horas. En ocasiones puntuales una gasolinera tarda en notificar el cambio o el portal oficial está sincronizándose.
- **¿La app gasta batería en segundo plano?**  
  No durante el uso normal. El seguimiento GPS continuo en segundo plano solo se enciende si eres usuario PRO y tienes activado el **Copiloto** con al menos una gasolinera (🔔) y una distancia seleccionadas. Al desactivar las alertas, el GPS se detiene por completo.
- **¿Por qué cambian los colores (verde, naranja, rojo) al hacer zoom en el mapa?**  
  El semáforo se calcula de forma inteligente sobre las estaciones visibles en tu pantalla en ese momento. Al acercarte a un barrio o ciudad, la app compara solo las estaciones locales para mostrarte en verde la mejor opción de esa zona.
- **¿Qué diferencia hay entre la campana de aviso por voz y el monitor de precio?**  
  La **campana (🔔)** activa el aviso hablado del **Copiloto** mientras conduces al acercarte a la gasolinera. El **Monitor de precio** vigila si el importe del combustible baja del precio objetivo que hayas fijado y te avisa con una notificación.

### Solución de problemas habituales

| Problema | Causa probable | Solución práctica |
| :--- | :--- | :--- |
| *«Error al cargar datos. Comprueba tu conexión a internet.»* | Sin cobertura móvil/Wi-Fi o fallo temporal del portal oficial. | Comprueba tu conexión y pulsa **Reintentar** o el icono **Recargar precios** arriba a la derecha. |
| No aparecen gasolineras cerca o sale un filtro vacío | Tienes activado **24 Horas**, **Favoritas**, el **Deslizador de Precios** muy a la izquierda o marcas ocultas. | Desactiva filtros temporales, mueve el deslizador hacia **Todas 🔴** o pulsa **Mostrar todos** en **Configuración → General**. |
| La app inicia en Madrid en lugar de tu ciudad | El permiso de **Ubicación** no fue concedido o el GPS del móvil está apagado. | Activa el GPS en tu teléfono, concede el permiso de ubicación en los ajustes de Android y pulsa **Mi Ubicación**. |
| El Copiloto por Voz no habla con la pantalla apagada | Faltan permisos de notificaciones, no hay estaciones con campana 🔔 o el volumen multimedia/Bluetooth está bajo. | Comprueba que tienes una estación con 🔔 activa, al menos una distancia marcada en **Configuración → Alertas** y pulsa **Probar locución de aviso por voz**. |
| Los precios parecen desactualizados | Copia local antigua tras estar sin conexión. | Pulsa **Recargar precios** en la barra superior o usa **Vaciar Caché Local de Precios MITECO** en **Configuración → Info y Legal**. |

---

## 6. Nota sobre las capturas de este manual

> [!NOTE]
> Las capturas de pantalla de este documento (`assets/manual_01_inicio.png` a `assets/manual_05_ajustes.png`) son maquetas visuales de alta fidelidad generadas a partir de los colores corporativos, iconos y textos reales de GasoMax porque este entorno no dispone de emulador Android con aceleración gráfica.
>
> **Cómo sustituirlas por capturas en vivo:** conecta un dispositivo Android o inicia un emulador, captura cada pantalla y guarda los archivos con el mismo nombre exacto (`manual_01_inicio.png`, `manual_02_mapa_slider.png`, `manual_03_ruta.png`, `manual_04_detalle_alertas.png` y `manual_05_ajustes.png`) tanto en `docs/assets/` como en `app/src/main/res/drawable-nodpi/`.
