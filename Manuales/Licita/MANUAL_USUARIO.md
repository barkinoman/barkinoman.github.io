<div align="center">
  <img src="assets/licitapp_icon_512.png" alt="Icono oficial de LicitApp" width="110" />
  <h1>Manual de Usuario de LicitApp</h1>
  <p><strong>Tu asistente móvil para descubrir, filtrar y vigilar licitaciones públicas en España</strong></p>
  <img src="assets/licitapp_feature_graphic_1024x500.png" alt="Banner oficial de LicitApp" width="100%" />
</div>

---

## 1. Bienvenida y resumen

**LicitApp** te permite consultar desde el móvil todas las licitaciones y contratos públicos publicados en la **Plataforma de Contratación del Sector Público (PLACSP)** de España. Está pensada para empresas, autónomos, consultoras y profesionales que quieren localizar oportunidades de negocio público sin perder tiempo revisando portales web complejos.

### ¿Qué problema resuelve?
- **Ahorra tiempo:** Reúne en una sola pantalla las convocatorias de Ministerios, Comunidades Autónomas, Ayuntamientos y contratos menores.
- **No se te escapa ninguna fecha:** Te avisa cuando se publica un contrato que encaja con tu sector o cuando está a punto de vencer el plazo de una licitación que te interesa.
- **Todo a un toque:** Consulta el presupuesto, los pliegos oficiales y guarda la fecha límite directamente en tu Google Calendar.

### Requisitos del dispositivo
- **Sistema operativo:** Teléfono o tablet con **Android 7.0 o superior**.
- **Conexión a Internet:** Necesaria para descargar las convocatorias actualizadas y cargar el mapa.

### Permisos explicados de forma sencilla
Para ofrecerte todas sus funciones, la aplicación puede solicitarte los siguientes permisos:

| Permiso | ¿Para qué se usa? |
| :--- | :--- |
| **Acceso a Internet y estado de red** | Descargar las licitaciones oficiales actualizadas y mostrar el mapa de España. |
| **Notificaciones** | Enviarte avisos cuando aparezcan contratos nuevos, coincidencias con tus alertas o vencimientos próximos de tus favoritas. |
| **Ejecución en segundo plano** | Mantener la descarga de listas largas y la vigilancia de alertas activa aunque cambies de aplicación o bloquees la pantalla. |
| **Inicio al encender el teléfono** | Reactivar automáticamente tus alertas si reinicias el móvil (solo si activas esta opción en Ajustes). |
| **Compras en Google Play** | Gestionar la activación o restauración de la versión **LicitApp PRO** de forma segura. |

> [!NOTE]
> LicitApp no requiere registro ni creación de cuenta. Tus favoritas, filtros y alertas se guardan exclusivamente en tu propio dispositivo.

---

## 2. Primeros pasos

### Instalación y primera apertura
1. Descarga e instala **LicitApp** en tu dispositivo Android.
2. Al abrir la aplicación por primera vez, acepta el permiso de **Notificaciones** si deseas recibir avisos de nuevas licitaciones.
3. Espera unos segundos mientras se realiza la **descarga inicial**: verás un aviso indicando el progreso (*«Descargando primeras licitaciones…»*). En cuanto termine, aparecerán los contratos más recientes listos para explorar.

### Recorrido por la pantalla principal

![Pantalla principal Buscador con elementos numerados](assets/manual_01_inicio.png)

| N.º | Icono | Elemento | Qué hace |
| :-: | :---: | :--- | :--- |
| **1** | <img src="assets/icons/help.svg" width="20" /> <img src="assets/icons/refresh.svg" width="20" /> | **Ayuda y Recargar** | Abre este **Manual de Usuario** (`?`) o descarga las últimas licitaciones publicadas (`↻`). Si hay novedades pendientes, verás un número rojo sobre el botón de recarga. |
| **2** | <img src="assets/icons/filter.svg" width="20" /> | **Orden y Filtros** | Permite ordenar por fecha o importe y desplegar el panel de **Filtros avanzados** (con un contador rojo si tienes filtros activos). |
| **3** | — | **Tarjetas de licitación** | Muestran el estado (*Publicada*, *En evaluación*, *Adjudicada*…), el canal, el código de sector (CPV), el organismo, la provincia, el plazo, el presupuesto y el botón de **Google Calendar**. |
| **4** | <img src="assets/icons/map.svg" width="20" /> | **Botón Mapa / Lista** | Alterna al instante entre el listado de contratos y el **Mapa interactivo** geolocalizado por toda España. |
| **5** | <img src="assets/icons/search.svg" width="18" /> <img src="assets/icons/agrupadas.svg" width="18" /> <img src="assets/icons/favoritas.svg" width="18" /> <img src="assets/icons/monitor.svg" width="18" /> <img src="assets/icons/configuracion.svg" width="18" /> | **Barra de navegación** | Te mueve entre las 5 secciones: **Buscador**, **Agrupadas**, **Favoritas**, **Monitor** y **Configuración**. En tablets o pantallas anchas aparece en el lateral izquierdo. |

> [!TIP]
> En la cabecera, junto al título **LicitApp**, encontrarás el icono <img src="assets/icons/info.svg" width="16" /> para consultar el origen oficial de los datos públicos y la insignia <img src="assets/icons/pro.svg" width="16" /> **PRO** si aún usas la versión gratuita.

---

## 3. Guía por funcionalidades y flujos principales

### Flujo general de trabajo en LicitApp

```mermaid
flowchart LR
    A["Abrir Buscador"] --> B["Filtrar por Canal, Provincia, CPV o Importe"]
    B --> C{"¿Cómo explorar?"}
    C -->|Listado| D["Revisar tarjetas y ordenar"]
    C -->|Mapa| E["Tocar píldoras en el mapa"]
    D --> F["Abrir ficha y descargar pliegos"]
    E --> F
    F --> G["Guardar en Favoritas ❤️"]
    F --> H["Añadir plazo a Google Calendar 📅"]
    G --> I["Recibir avisos antes del cierre ⏳"]
```

---

### 3.1. Buscar y filtrar licitaciones
**Objetivo:** Encontrar rápidamente contratos públicos que encajen con tu actividad y presupuesto.

1. En la pestaña **Buscador**, toca **Canal** para elegir entre *Todas*, *General*, *CC.AA. Agregadas* o *Contratos Menores*.
2. Toca **Estados** para seleccionar uno o varios estados (por ejemplo, *Publicada* para ver solo licitaciones abiertas a oferta).
3. Pulsa **Más recientes** si prefieres ordenar por *Actualizadas (PLACSP)*, *Mayor importe (€)* o *Menor importe (€)*.
4. Toca el botón **Filtros** para abrir el panel avanzado:
   - Escribe palabras clave, el nombre de un organismo o un número de expediente en el buscador superior.
   - Selecciona una o varias **Provincias** y **Categorías CPV**.
   - Define un **Importe mínimo** o **máximo (€)** y una **Fecha límite** mínima (con accesos rápidos como *Hoy*, *+7 días* o *+15 días*).
   - Activa **Solo favoritas** si quieres filtrar únicamente entre tus guardadas.
5. Si quieres empezar de cero, pulsa **Restablecer**.

**Resultado esperado:** La lista se actualiza al instante mostrando solo los contratos que cumplen tus criterios.

---

### 3.2. Explorar contratos en el Mapa interactivo
**Objetivo:** Visualizar dónde se ubican las licitaciones sobre el mapa de España.

![Panel de filtros avanzados y mapa interactivo](assets/manual_02_filtros_mapa.png)

1. Aplica los filtros que desees en **Buscador** (opcional).
2. Toca el botón flotante **Mapa** en la esquina inferior derecha.
3. Desplázate y haz zoom sobre el mapa: verás etiquetas compactas con el sector y el importe aproximado (por ejemplo, `7220 • 245 k€`).
4. Toca cualquier etiqueta para ver en la parte inferior una tarjeta resumen con el título, estado y presupuesto.
5. Pulsa **Ver licitación** para abrir su ficha completa, o toca el botón flotante **Lista** para volver al listado normal.

**Resultado esperado:** Localizas de un vistazo las oportunidades por zona geográfica sin que las etiquetas se tapen entre sí.

---

### 3.3. Consultar la ficha técnica, descargar pliegos y agendar el plazo
**Objetivo:** Revisar toda la información oficial de un contrato antes de preparar tu oferta.

![Ficha de detalle de licitación con pliegos y botones de acción](assets/manual_03_detalle_pliegos.png)

1. Toca cualquier tarjeta de licitación (en el listado o desde el mapa).
2. En la parte superior puedes marcarla como **Favorita** (❤️), **compartirla** o cerrarla.
3. Revisa el bloque de datos principales: órgano de contratación, presupuesto, código CPV, provincia y fecha límite de presentación.
4. Desplázate hacia **Pliegos y documentación oficial** para abrir o descargar los documentos adjuntos (como el pliego administrativo *PCAP* o el técnico *PPTP*) y consultar la **Cronología de publicaciones**.
5. En la barra inferior tienes dos accesos directos:
   - **Abrir expediente en PLACSP oficial:** abre la página oficial en tu navegador.
   - **Añadir fecha límite a Google Calendar:** crea un evento en tu calendario con el expediente, órgano, importe y enlace.

**Resultado esperado:** Tienes toda la documentación y el recordatorio de cierre listos en tu calendario.

---

### 3.4. Organizar por Agrupadas y gestionar Favoritas
**Objetivo:** Ver el volumen de contratación agrupado y hacer seguimiento de tus expedientes clave.

![Pantallas Agrupadas y Mis Favoritas](assets/manual_04_agrupadas_favoritas.png)

#### Pestaña Agrupadas
1. Entra en **Agrupadas** <img src="assets/icons/agrupadas.svg" width="16" /> en la barra inferior.
2. Elige el criterio de agrupación en la parte superior: **Órgano**, **Provincia**, **CPV** o **Estado**.
3. Toca cualquier grupo para desplegar sus contratos y ver el importe total acumulado, o usa el botón superior derecho para expandir/contraer todos.

#### Pestaña Favoritas
1. Entra en **Favoritas** <img src="assets/icons/favoritas.svg" width="16" /> para ver tus licitaciones guardadas (el globo rojo te indica cuántas tienes).
2. Usa el buscador interno para localizar rápidamente un expediente guardado.
3. Abre el panel de **avisos de favoritas** para activar alertas automáticas si cambia algo en PLACSP o cuando falten **1, 2, 3, 5 días o 1 semana** para el fin de plazo.

> [!IMPORTANT]
> Cuando vacíes la base de datos desde Configuración para liberar espacio, **tus licitaciones favoritas se conservan protegidas** y no se borran.

---

### 3.5. Configurar el Monitor y recibir alertas automáticas
**Objetivo:** Dejar que LicitApp vigile por ti y te avise en el móvil cuando aparezca una oportunidad.

![Pantalla Monitor con estado activo y alertas](assets/manual_05_monitor_alertas.png)

```mermaid
flowchart TD
    A["Creas una regla en Mis Alertas"] --> B["Activas el interruptor de Monitor"]
    B --> C["LicitApp comprueba nuevas publicaciones según tu intervalo"]
    C --> D{"¿Hay coincidencias?"}
    D -->|Sí| E["Recibes una notificación en el móvil 🔔"]
    E --> F["Se guarda en la pestaña Avisos para revisarlo cuando quieras"]
    D -->|No| C
```

1. Ve a la pestaña **Monitor** <img src="assets/icons/monitor.svg" width="16" />.
2. En la tarjeta superior, activa el interruptor principal para que aparezca **MONITOREO DE FILTROS ACTIVO**. Si quieres revisar al instante sin esperar al intervalo automático, pulsa **Comprobar ahora**.
3. En la sub-pestaña **Mis Alertas**, toca **Nueva Alerta**:
   - Ponle un nombre descriptivo (ej. *«Obras Galicia > 50k»*).
   - Indica palabras clave, órgano de contratación, provincias, categorías CPV, rango de importes y estados que te interesen.
   - Guarda la regla (puedes activarla o pausarla cuando quieras con su interruptor).
4. En la sub-pestaña **Avisos**, consulta el **Historial de avisos** con todas las coincidencias detectadas y márcalas como favoritas (❤️) con un toque.

> [!TIP]
> La versión gratuita permite hasta **2 alertas activas** simultáneas. Con **LicitApp PRO** puedes crear alertas ilimitadas y comprobar cada 1 minuto.

---

## 4. Ajustes, LicitApp PRO y gestión de datos

En la pestaña de **Configuración** <img src="assets/icons/configuracion.svg" width="16" /> (**Configuración y Parámetros**) encontrarás cinco secciones organizadas en pestañas superiores:

![Pantalla Configuración y Parámetros](assets/manual_06_configuracion.png)

| Pestaña | Qué puedes ajustar aquí |
| :--- | :--- |
| **Monitoreo** | Activa el **Monitoreo de Nuevas Licitaciones** (aviso general de novedades) y el **Monitoreo de Filtros**, elige el **Intervalo de comprobación** (desde 1 min en PRO hasta 2 horas), activa **Iniciar con el dispositivo**, **Vibración en alertas** y los avisos de favoritas. |
| **Sindicación** | Activa o desactiva canales (*General*, *CC.AA. Agregadas*, *Contratos Menores*) para ahorrar datos, y elige cuántas **páginas** quieres descargar en cada sincronización (página 1 para lo más reciente; más páginas para traer historial de días previos). |
| **Pantalla** | Elige entre mantener el **Modo claro corporativo** fijo las 24 horas, activar el **Modo oscuro permanente** o habilitar el **Cambio automático día/noche** según el horario del teléfono. |
| **Memoria** | Consulta cuántas licitaciones hay guardadas en el teléfono y pulsa el botón de vaciado si deseas limpiar contratos antiguos (conservando siempre tus **Favoritas**). |
| **Privacidad** | Consulta el aviso legal, la política de **0 cookies** propias, la información sobre anuncios y el enlace directo a la política de privacidad completa. |

### Acceso rápido al Manual de Usuario y LicitApp PRO
- En la parte superior de **Configuración** verás la tarjeta **LicitApp PRO** para desbloquear la licencia vitalicia de pago único (sin anuncios, alertas ilimitadas, hasta 100 páginas de historial, avisos de favoritas e intervalos rápidos de 1, 2 y 3 minutos) o **restaurar una compra previa**.
- Justo debajo tienes la tarjeta **Manual de Usuario** para volver a consultar esta guía en cualquier momento.

---

## 5. Preguntas frecuentes (FAQ) y solución de problemas

<details>
<summary><strong>No recibo notificaciones de mis alertas aunque el Monitor está activo</strong></summary>

1. Comprueba en los **Ajustes de Android** > *Aplicaciones* > *LicitApp* > *Notificaciones* que los permisos están permitidos.
2. Verifica en **Configuración > Monitoreo** que el interruptor correspondiente (*Monitoreo de Filtros* o *Nuevas Licitaciones*) está encendido.
3. En algunos teléfonos con ahorro de batería agresivo, conviene excluir a LicitApp de la optimización de batería para que pueda comprobar novedades en segundo plano.

</details>

<details>
<summary><strong>La lista está vacía o no aparecen licitaciones tras aplicar un filtro</strong></summary>

- Revisa si tienes varios filtros combinados a la vez (por ejemplo, una provincia concreta + un importe mínimo muy alto + *Solo favoritas*).
- En el panel de **Filtros**, pulsa **Restablecer** para volver a ver todos los contratos disponibles.
- Si acabas de instalar la app, pulsa el botón de recarga `↻` arriba a la derecha y espera a que finalice la barra de progreso.

</details>

<details>
<summary><strong>¿Por qué no aparecen algunos contratos de hace varias semanas?</strong></summary>

- Por defecto se descarga la página más reciente para que la actualización sea rápida y consuma pocos datos.
- Ve a **Configuración > Sindicación** y aumenta el número de páginas por sincronización (hasta 5 páginas en versión gratuita o hasta 100 páginas en LicitApp PRO), luego pulsa `↻` en el **Buscador**.

</details>

<details>
<summary><strong>¿Se borran mis licitaciones favoritas si limpio la memoria?</strong></summary>

- **No.** Al vaciar la memoria desde **Configuración > Memoria**, la aplicación elimina únicamente las licitaciones normales para liberar espacio, manteniendo intactas todas tus **Favoritas** y sus avisos.

</details>

<details>
<summary><strong>Cambié de teléfono o reinstalé la app, ¿cómo recupero LicitApp PRO?</strong></summary>

- Asegúrate de usar la misma cuenta de Google Play con la que realizaste la compra.
- Abre **Configuración**, toca la tarjeta **LicitApp PRO** y pulsa **Restaurar compras previas**.

</details>

> [!WARNING]
> LicitApp muestra información pública procedente directamente de la Plataforma de Contratación del Sector Público (PLACSP). Ante cualquier duda legal o plazo oficial, verifica siempre el expediente en el enlace oficial del portal pulsando **Abrir expediente en PLACSP oficial** dentro de la ficha.

---

### Nota sobre las imágenes del manual
Las capturas incluidas en `docs/assets/` son maquetas visuales de alta fidelidad generadas a partir de los colores corporativos, tipografía y textos reales de la aplicación al no haber un dispositivo/emulador conectado durante su creación. Si en el futuro deseas sustituirlas por capturas tomadas en un dispositivo real, basta con reemplazar los archivos `manual_01_inicio.png` a `manual_06_configuracion.png` en `docs/assets/` (y en `app/src/main/res/drawable-nodpi/` para la ayuda integrada) manteniendo exactamente los mismos nombres de archivo.
