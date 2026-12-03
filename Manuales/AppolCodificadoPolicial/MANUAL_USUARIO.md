<div align="center">
  <img src="assets/app_icon.png" alt="Logotipo de Codificado Policial Appol" width="112" />
  <h1>Manual de Usuario — Codificado Policial Appol</h1>
  <p><strong>Guía práctica de consulta táctica en patrulla (100 % sin conexión)</strong></p>
  <p>Versión de la guía: 2.0.3 · Compatible con Android 7.0 o superior</p>
</div>

---

## 1. Bienvenida y Resumen

**Codificado Policial Appol** es una herramienta de bolsillo diseñada para agentes de las Fuerzas y Cuerpos de Seguridad (Policía Local, Guardia Civil, Policía Nacional y agentes de movilidad) que necesitan localizar de forma inmediata infracciones, importes, detracción de puntos y preceptos legales durante el servicio en la vía pública.

### ¿Qué problema resuelve?
Cuando trabajas en sótanos, garajes comunitarios, túneles o zonas rurales sin cobertura móvil, consultar un codificado en internet resulta imposible. **Codificado Policial Appol** guarda todo el catálogo de normas e infracciones dentro de tu propio teléfono para que obtengas respuestas al instante, **sin depender de datos móviles ni Wi-Fi**.

> [!IMPORTANT]
> **Aviso sobre fuentes oficiales y carácter informativo:** Esta aplicación es una herramienta técnica independiente de consulta profesional. No representa ni está vinculada a ningún organismo público. Todos los textos legales proceden de fuentes públicas oficiales (Boletín Oficial del Estado, Dirección General de Tráfico, Ministerio de Transportes y Ministerio del Interior).

### Requisitos y permisos explicados de forma sencilla
* **Versión de Android:** Funciona en cualquier teléfono o tablet con **Android 7.0 o superior**.
* **Permiso de conexión a Internet y estado de red:** La consulta diaria funciona **100 % sin conexión**. Este permiso solo se utiliza cuando tú decides comprobar si hay reformas legales nuevas en el servidor, cuando pulsas para abrir una norma oficial en el BOE o para mostrar anuncios informativos si tu versión los incluye.
* **Micrófono (opcional, gestionado por el sistema):** Si activas la búsqueda por voz, el propio teclado o asistente de voz de Android te pedirá permiso para escucharte y transcribir tu consulta.

---

## 2. Primeros Pasos y Recorrido Principal

### Instalación y primer arranque
1. Instala **Codificado Policial Appol** en tu dispositivo Android y ábrela desde el icono de tu pantalla de inicio.
2. En el primer arranque verás brevemente el mensaje *"Cargando catálogo policial... Preparando normativa..."* mientras se prepara el catálogo en el dispositivo (solo tarda unos segundos).
3. Una vez lista, entrarás directamente en la pantalla principal de **Búsqueda**.

> [!TIP]
> Si acabas de instalar la aplicación y tienes conexión Wi-Fi o datos, pulsa el icono de **Actualizaciones** en la esquina superior derecha para asegurarte de tener la última versión del catálogo legislativo.

### Recorrido por la pantalla principal

![Pantalla principal de Búsqueda con elementos numerados](assets/manual_01_inicio.png)

| N.º | Icono | Elemento en pantalla | ¿Para qué sirve? |
| :---: | :---: | :--- | :--- |
| **1** | <img src="assets/icons/sync.svg" width="20" /> <img src="assets/icons/settings.svg" width="20" /> <img src="assets/icons/help_outline.svg" width="20" /> | **Barra superior** | Acceso rápido a **Actualizaciones** (con indicador rojo si hay cambios pendientes), **Ajustes** y este **Manual de Usuario**. |
| **2** | <img src="assets/icons/search.svg" width="20" /> <img src="assets/icons/mic.svg" width="20" /> | **Buscador y dictado por voz** | Escribe un término (*"alcoholemia"*, *"patinete"*) o un número de artículo (*"20.1"*). Toca el micrófono para dictar tu búsqueda. |
| **3** | — | **Filtros de ámbito, ley y puntos** | Filtra por ámbito (**Todas**, **Nacional**, **Autonómica**, **Local**), elige una ley concreta o filtra por detracción de **Puntos DGT** (`2+`, `4+`, `6 pts`). |
| **4** | <img src="assets/icons/star.svg" width="20" /> | **Tarjeta de infracción** | Muestra el artículo, su calificación (*Leve*, *Grave*, *Muy Grave*), la bandera del ámbito, el hecho denunciado, la multa (con pronto pago) y los puntos. Toca la estrella para guardarla en **Favoritos**. |
| **5** | <img src="assets/icons/account_tree.svg" width="20" /> <img src="assets/icons/menu_book.svg" width="20" /> | **Barra de navegación inferior** | Cambia entre las 4 secciones principales: **Búsqueda**, **Materia**, **Normas** y **Favoritos**. |

> [!NOTE]
> El filtro **Puntos DGT** se oculta automáticamente cuando seleccionas ámbito **Autonómica** o **Local**, o una norma que no conlleva pérdida de puntos, para mantener la pantalla despejada.

---

## 3. Guía por Funcionalidades y Flujos Principales

### Flujo de consulta rápida en patrulla

```mermaid
flowchart LR
    A["Abrir Búsqueda"] --> B["Escribir palabra clave, artículo o dictar por voz"]
    B --> C{"¿Demasiados resultados?"}
    C -- "Sí" --> D["Filtrar por Ámbito, Ley o Puntos DGT"]
    C -- "No" --> E["Revisar tarjeta de infracción"]
    D --> E
    E --> F["Tocar tarjeta para abrir Ficha Completa"]
    F --> G["Copiar para atestado / Guardar nota / Ver BOE"]
```

---

### 3.1. Buscar una infracción por texto, artículo o voz
* **Objetivo:** Encontrar en segundos el precepto exacto para un boletín de denuncia.
* **Pasos:**
  1. En la pestaña **Búsqueda**, toca la barra superior que indica *"Buscar artículo (ej. '20'), concepto ('móvil', 'vmp')..."*.
  2. Escribe una palabra clave (no importa si usas mayúsculas o tildes) o el número de artículo. También puedes tocar el icono del micrófono <img src="assets/icons/mic.svg" width="16" /> y dictar en voz alta.
  3. Si quieres acotar la lista, selecciona **Nacional**, **Autonómica** o **Local**, o despliega **Todas las Leyes** y **Puntos DGT**.
  4. Para reiniciar todos los filtros de golpe, pulsa el icono de limpiar filtros <img src="assets/icons/filter_off.svg" width="16" /> que aparece en ámbar a la derecha.
* **Resultado esperado:** Los resultados aparecen al instante con las palabras coincidentes resaltadas en color ámbar para facilitar la lectura nocturna o bajo el sol. Si no hay coincidencia exacta, la app puede sugerirte sinónimos habituales pulsables en la parte superior.

---

### 3.2. Consultar la ficha completa, copiar para atestado y añadir notas
* **Objetivo:** Ver todos los detalles legales de una infracción, copiar el texto formateado o guardar un recordatorio personal de patrulla.

![Ficha completa de infracción y notas de patrulla](assets/manual_02_detalle_articulo.png)

* **Pasos:**
  1. Toca sobre cualquier tarjeta de infracción para abrir su ficha completa.
  2. En la cabecera (**1**) puedes marcar o desmarcar el artículo como **Favorito** con la estrella o cerrar la ficha.
  3. Revisa el **Hecho denunciado**, el importe de la **Sanción** con su cálculo automático de pronto pago y la **Detracción** de puntos (**2**).
  4. Pulsa **Copiar para atestado** (**3**) para copiar todo el texto estructurado al portapapeles de tu teléfono y pegarlo en otra aplicación o informe. Si necesitas contrastar el texto legal completo, pulsa **Ver BOE**.
  5. En el bloque **Notas de patrulla** (**4**), escribe cualquier observación operativa o recordatorio para futuras intervenciones.
* **Resultado esperado:** Tus notas y favoritos quedan guardados de forma segura en tu dispositivo y se conservarán incluso cuando actualices la aplicación o el catálogo de normas.

---

### 3.3. Explorar por Materia y gestionar el catálogo de Normas
* **Objetivo:** Navegar por el catálogo agrupado por temas o instalar y desinstalar leyes según tu demarcación.

![Catálogo modular de Normas con estado de instalación](assets/manual_03_materia_normas.png)

* **Consultar por Materia:**
  1. Toca **Materia** <img src="assets/icons/account_tree.svg" width="16" /> en la barra inferior.
  2. Elige el criterio de agrupación (**Temas**, **Artículos**, **Títulos**, **Calificaciones**, **Puntos** o **Multas**) y, si lo deseas, filtra por una ley concreta.
  3. Toca cualquier grupo para desplegar sus artículos.
* **Gestionar Normas (Catálogo modular):**
  1. Toca **Normas** <img src="assets/icons/menu_book.svg" width="16" /> en la barra inferior.
  2. Usa el buscador superior o los botones **Todas**, **Nacional**, **Autonómica** y **Local** (**1**) para localizar una ley.
  3. Toca sobre una tarjeta para desplegar su ficha: verás su estado (**2**, *Instalada* con icono <img src="assets/icons/verified.svg" width="16" /> o *En Servidor* con icono <img src="assets/icons/cloud_download.svg" width="16" />), el botón **Desinstalar** o **Descargar e Instalar**, y un recuadro ámbar (**4**) con las **Modificaciones recientes** si la norma ha sufrido reformas.
  4. Las normas disponibles en la nube muestran acceso directo para descargarlas (**3**) cuando tengas conexión.
* **Resultado esperado:** Solo tendrás activas en el buscador las leyes que realmente utilizas en tu servicio diario, ahorrando espacio y ganando claridad.

---

### 3.4. Guardar Favoritos y actualizar el catálogo (OTA)
* **Objetivo:** Tener a mano tus infracciones más habituales y mantener el codificado al día sin reinstalar la app.

```mermaid
flowchart TD
    A["Tocar icono Actualizaciones 🔄"] --> B["Pulsar 'Comprobar actualizaciones'"]
    B --> C{"¿Hay nueva versión disponible?"}
    C -- "No" --> D["Mensaje: Base de datos al día"]
    C -- "Sí" --> E["Aparece tarjeta 'Versión Online'"]
    E --> F["Pulsar 'Descargar e instalar actualizaciones'"]
    F --> G["Catálogo actualizado y favoritos intactos"]
```

![Pantalla de Actualizaciones con versión local y descarga](assets/manual_04_favoritos_sync.png)

* **Favoritos:**
  1. Pulsa la estrella <img src="assets/icons/star.svg" width="16" /> en cualquier tarjeta o ficha para añadirla.
  2. Entra en la pestaña **Favoritos** de la barra inferior para consultar tu lista personal (el icono muestra un contador rojo con el número de elementos guardados).
* **Actualizaciones:**
  1. Toca el icono de **Actualizaciones** <img src="assets/icons/sync.svg" width="16" /> en la barra superior.
  2. En la pestaña **Versión local** (**1**), revisa tu versión actual y la fecha de última sincronización, y pulsa **Comprobar actualizaciones** (**2**).
  3. Si existe una nueva versión, aparecerá una tarjeta verde con el botón **Descargar e instalar actualizaciones** (**3**).
  4. Cambia a la pestaña **Modificaciones** para consultar en detalle qué artículos han cambiado recientemente.
* **Resultado esperado:** El catálogo se actualiza en segundos manteniendo intactos todos tus favoritos y notas personales.

---

## 4. Ajustes, Personalización y Gestión de Datos

Accede pulsando el icono de rueda dentada <img src="assets/icons/settings.svg" width="18" /> en la esquina superior derecha. La pantalla se divide en dos pestañas: **Buscador** y **General**.

![Pantalla de Ajustes generales y gestión de datos](assets/manual_05_ajustes_privacidad.png)

### Pestaña Buscador
* **Búsqueda avanzada (operador AND):** Desactivada por defecto para buscar la frase exacta. Actívala si quieres encontrar todas las palabras escritas aunque aparezcan en distinto orden.
* **Buscar palabras completas:** Evita coincidencias parciales (por ejemplo, buscar *"peatón"* no mostrará *"peatonal"*).
* **Profundizar búsqueda:** Incluye también el tema, el título, las observaciones y los comentarios de cada infracción.
* **Búsqueda de sinónimos y Modo de búsqueda de sinónimos:** Elige entre **Modo 1** (muestra sugerencias pulsables si no hay resultados) o **Modo 2** (busca sinónimos automáticamente).
* **Buscar mientras se escribe:** Muestra resultados en tiempo real sin tener que pulsar la lupa del teclado.
* **Resaltar resultado:** Destaca en ámbar de alto contraste las palabras encontradas.

### Pestaña General, Privacidad y Borrado de Datos
1. **Visualización y navegación (**2**):** Activa o desactiva el **Botón flotante 'Subir al inicio'**, el **Botón flotante de dictado por voz** y la **Barra de desplazamiento rápido (FastScroller)** con burbuja lateral de artículo.
2. **Ayuda y Manual de Usuario (**3**):** Abre este manual integrado en cualquier momento sin necesidad de conexión.
3. **Privacidad, Cookies y Gestión de Datos (**4**):** Toca **Información de cookies y gestión de datos** para consultar la política de privacidad (sin telemetría personal ni rastreo de búsquedas) y acceder a tres acciones de mantenimiento:
   * **Restablecer ajustes de búsqueda:** Vuelve las opciones del buscador a su estado original.
   * **Vaciar todos los artículos favoritos:** Elimina de golpe todas las estrellas guardadas (pide confirmación previa).
   * **Limpiar memoria caché y optimizar índices:** Libera espacio temporal y optimiza la velocidad del buscador.

> [!WARNING]
> La acción **Vaciar todos los artículos favoritos** no se puede deshacer una vez confirmada. Úsala únicamente si deseas limpiar tu lista personal por completo.

---

## 5. Preguntas Frecuentes (FAQ) y Solución de Problemas

<details>
<summary><strong>1. ¿Puedo usar la aplicación en un sótano o zona rural sin cobertura?</strong></summary>
<p>Sí. Todas las leyes instaladas y el buscador funcionan 100 % sin conexión a internet. Solo necesitarás cobertura puntual si deseas comprobar actualizaciones nuevas o abrir un enlace externo al BOE.</p>
</details>

<details>
<summary><strong>2. No encuentro una infracción aunque sé que existe. ¿Qué hago?</strong></summary>
<p>Comprueba primero que no tengas un filtro activo (Ámbito, Ley o Puntos DGT) tocando el icono de limpiar filtros. Si sigue sin aparecer, verifica en <strong>Normas</strong> que esa ley esté instalada, o activa <strong>Búsqueda avanzada</strong> y <strong>Profundizar búsqueda</strong> en <strong>Ajustes &gt; Buscador</strong>.</p>
</details>

<details>
<summary><strong>3. ¿Perderé mis favoritos y notas de patrulla al actualizar la app o el catálogo?</strong></summary>
<p>No. Tus favoritos y notas personales se almacenan de forma independiente en tu dispositivo y se conservan intactos tras actualizar el catálogo o instalar una nueva versión de la aplicación.</p>
</details>

<details>
<summary><strong>4. El reconocimiento de voz no funciona o da error</strong></summary>
<p>Asegúrate de tener habilitado el dictado por voz en los ajustes de Google/teclado de tu teléfono Android y de conceder permiso de micrófono cuando el sistema lo solicite.</p>
</details>

<details>
<summary><strong>5. ¿Por qué no aparece el filtro de "Puntos DGT"?</strong></summary>
<p>El filtro de puntos solo se muestra cuando estás consultando normas de ámbito nacional que contemplan detracción de puntos. Si seleccionas <strong>Autonómica</strong>, <strong>Local</strong> o una ordenanza municipal, el filtro se oculta automáticamente.</p>
</details>

<details>
<summary><strong>6. La aplicación tarda en responder al escribir o no muestra cambios tras una actualización</strong></summary>
<p>Entra en <strong>Ajustes &gt; General &gt; Información de cookies y gestión de datos</strong> y pulsa <strong>Limpiar memoria caché y optimizar índices</strong>. Esto regenera el índice de búsqueda sin borrar tus favoritos.</p>
</details>

---

> [!NOTE]
> **Origen de las capturas de este manual:** Las imágenes mostradas en esta guía (`assets/manual_01_inicio.png` a `assets/manual_05_ajustes_privacidad.png`) son maquetas visuales de alta fidelidad generadas con la paleta de colores, iconos y textos reales de la aplicación. Para sustituirlas por capturas en vivo de un dispositivo físico o emulador, realiza las capturas con `adb shell screencap -p` y reemplaza los archivos conservando exactamente los mismos nombres en `docs/assets/` y `android-app/app/src/main/res/drawable-nodpi/`.
