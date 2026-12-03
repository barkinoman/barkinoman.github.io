<div align="center">

<img src="assets/app_icon.png" alt="Icono de TrackLibre" width="112" />

# Manual de Usuario — TrackLibre: Caminos Públicos

**Consulta, identifica y guarda caminos públicos, vías pecuarias y cauces fluviales de España en tu móvil, incluso sin cobertura.**

![Banner de TrackLibre](assets/feature_banner.png)

</div>

---

## 1. Bienvenida y Resumen

**TrackLibre: Caminos Públicos** es una aplicación gratuita pensada para senderistas, ciclistas, ganaderos, agentes del medio natural y cualquier persona que recorra el campo en España. Te permite comprobar al instante sobre el mapa si una senda, pista o parcela es de **dominio público** (caminos rurales, vías pecuarias, carreteras o ríos) o una **finca particular**, utilizando la información pública oficial de la Dirección General del Catastro y del Instituto Geográfico Nacional (IGN).

> [!IMPORTANT]
> TrackLibre es una herramienta independiente con fines informativos y divulgativos. No representa ni sustituye a ningún organismo oficial. Sobre el terreno, respeta siempre la señalización local, las cancelas ganaderas, las propiedades privadas y la normativa medioambiental vigente.

### ¿Qué necesitas para usar TrackLibre?

| Requisito | Detalle para el usuario |
| :--- | :--- |
| **Versión de Android** | Android 8.0 (Oreo) o superior. |
| **Conexión a Internet** | Necesaria para ver las fotos aéreas por primera vez, consultar parcelas en directo y descargar municipios. Una vez descargado un municipio, puedes consultarlo **sin cobertura**. |
| **Espacio libre** | Entre 5 MB (solo caminos) y 35 MB (caminos + fotos satélite) por cada municipio que guardes para usar sin conexión. |

### Permisos explicados sin rodeos

TrackLibre no muestra publicidad, no crea cuentas de usuario ni envía tu posición a servidores externos:

- <img src="assets/icons/my_location.svg" width="18" /> **Ubicación (GPS y Red):** Solo se usa mientras tienes la aplicación abierta para situarte sobre el mapa y saber qué camino o parcela estás pisando en ese momento.
- <img src="assets/icons/downloads.svg" width="18" /> **Notificaciones y ejecución en segundo plano:** Sirve para mostrarte una barra de progreso cuando descargas un municipio completo y evitar que la descarga se corte si apagas la pantalla.
- <img src="assets/icons/saved.svg" width="18" /> **Almacenamiento interno:** Todo lo que guardas (caminos favoritos y municipios descargados) permanece únicamente en la memoria de tu teléfono.

---

## 2. Primeros Pasos y Recorrido por la Pantalla Principal

### Configuración inicial recomendada

1. **Instala y abre la aplicación:** Al iniciar por primera vez, verás la pantalla de bienvenida y pasarás directamente al mapa.
2. **Concede el permiso de ubicación:** Cuando Android te pregunte, elige *"Mientras se usa la aplicación"* para poder centrar el mapa en tu posición con un toque.
3. **Elige tu mapa base:** Si vas a caminar por montaña, la vista por defecto **PNOA Satélite (IGN)** te muestra fotografías aéreas reales; si prefieres curvas de nivel, puedes cambiar a **Topográfico (IGN)** desde el botón de capas.

### Recorrido por la pantalla `Mapa`

![Pantalla principal del mapa con controles numerados](assets/manual_01_mapa.png)

| N.º | Icono | Elemento en pantalla | Qué hace |
| :---: | :---: | :--- | :--- |
| **1** | <img src="assets/icons/search.svg" width="20" /> | **Indicador de Zoom (`Zoom: 17.0`)** | Muestra el acercamiento actual. Si lo tocas cuando estás lejos, acerca automáticamente el mapa al nivel ideal (`17.0`) para ver parcelas. |
| **2** | <img src="assets/icons/search.svg" width="20" /> | **Buscador desplegable** | Permite escribir un municipio, paraje, coordenadas o referencia catastral para viajar allí al instante. |
| **3** | <img src="assets/icons/help.svg" width="20" /> | **Ayuda (`?`)** | Abre este **Manual de Usuario** integrado dentro de la propia aplicación. |
| **4** | <img src="assets/icons/route.svg" width="20" /> | **Identificar caminos** | Resalta en color todos los caminos públicos visibles en la zona actual (requiere zoom 14 o mayor). |
| **5** | <img src="assets/icons/layers.svg" width="20" /> | **Capas del mapa** | Cambia entre satélite, callejero o topográfico, ajusta la transparencia del Catastro y activa el modo automático. |
| **6** | <img src="assets/icons/my_location.svg" width="20" /> | **Mi ubicación** | Centra el mapa exactamente donde te encuentras ahora mismo según el GPS. |
| **7** | <img src="assets/icons/inspect.svg" width="20" /> | **Inspeccionar** | Consulta la parcela situada bajo la retícula central del mapa y abre su **Ficha Catastral**. |

> [!TIP]
> También puedes pulsar el icono de información <img src="assets/icons/legend.svg" width="16" /> en la botonera derecha para abrir la **Leyenda del Catastro** y recordar qué significa cada color: **Verde** (camino rural), **Naranja** (vía pecuaria), **Morado** (carretera), **Azul** (río o embalse) y **Rojo** (finca privada).

---

## 3. Guía por Funcionalidades y Flujos Principales

### Flujo A: Comprobar si un camino es público o privado

**Objetivo:** Saber al instante la titularidad catastral del terreno que tienes delante o bajo tus pies.

```mermaid
flowchart LR
    A["Abre la pestaña Mapa"] --> B["Sitúa la retícula o toca el camino"]
    B --> C["Pulsa Inspeccionar"]
    C --> D{"¿Qué indica la Ficha Catastral?"}
    D -->|"Serie 9001–9999"| E["Dominio Público: se registra en memoria local"]
    D -->|"Serie 0001–8999"| F["Parcela Privada: respeta la propiedad"]
    E --> G["Pulsa Guardar si quieres archivarlo en Favoritos"]
```

![Ficha Catastral de un camino público](assets/manual_02_ficha.png)

1. Desplaza el mapa hasta situar la **retícula central** sobre el camino o parcela que quieres comprobar (o activa **Inspección al tocar** en capas para consultar simplemente tocando la pantalla).
2. Pulsa el botón verde **Inspeccionar** en la parte inferior.
3. En la **Ficha Catastral** (**1**) verás de inmediato la clasificación con su color identificativo (`CAMINO PÚBLICO`, `VÍA PECUARIA`, `CAUCE FLUVIAL / RÍO / EMBALSE`, `CARRETERA / VÍA PÚBLICA` o `PARCELA PRIVADA`).
4. Consulta los detalles oficiales (**2**): paraje, municipio, polígono, parcela, referencia catastral y coordenadas.
5. Si es un bien público, se guarda automáticamente en la memoria local del mapa; además puedes pulsar **Guardar** (**3**) para añadirlo a tu lista de **Guardados**, abrir su ficha oficial en **Sede Catastro** (**4**) o **Compartir** la ubicación.

---

### Flujo B: Resaltar caminos públicos de una zona completa

**Objetivo:** Ver de un vistazo todos los caminos públicos de un valle o paraje sin ir uno por uno.

1. Acércate en el mapa hasta que el indicador superior marque **Zoom 14.0 o superior**.
2. Pulsa el botón lateral **Identificar caminos** <img src="assets/icons/route.svg" width="18" />.
3. Espera unos segundos mientras la app consulta la cartografía oficial; los trazados aparecerán dibujados en su color correspondiente.
4. Si activas **Auto-identificar al desplazarse** dentro de **Capas del mapa** <img src="assets/icons/layers.svg" width="18" />, la app irá descubriendo los caminos automáticamente conforme muevas el mapa.

> [!NOTE]
> Todos los caminos que identificas quedan recordados en tu dispositivo. La próxima vez que pases por esa zona no necesitarás volver a descargarlos.

---

### Flujo C: Descargar un municipio para salir al campo sin cobertura

**Objetivo:** Llevar contigo todos los caminos y, si lo deseas, las fotos satélite de un término municipal antes de quedarte sin señal móvil.

```mermaid
flowchart TD
    A["Ve a la pestaña Descargas"] --> B["Toca Explorar"]
    B --> C["Filtra por Provincia o busca el municipio"]
    C --> D["Pulsa Descargar"]
    D --> E{"Elige el paquete"}
    E -->|"2–5 MB"| F["Solo caminos y parcelas"]
    E -->|"15–35 MB"| G["Caminos + Mapa Satélite PNOA"]
    F --> H["Descarga en segundo plano con notificación"]
    G --> H
    H --> I["Disponible en la pestaña Descargados sin conexión"]
```

![Pantalla de Descargas Offline y diálogo de opciones](assets/manual_03_descargas.png)

1. Toca **Descargas** <img src="assets/icons/downloads.svg" width="18" /> en la barra inferior y selecciona la pestaña **Explorar** (**1**).
2. Filtra por **Provincia** o escribe el nombre del pueblo en **Buscar municipio…** (**2**).
3. Pulsa **Descargar** en el municipio que necesites.
4. Elige entre (**3**):
   - **Solo caminos y parcelas:** Muy rápido y ligero (~2–5 MB). Ideal si solo necesitas comprobar qué caminos son públicos.
   - **Caminos + Mapa Satélite PNOA:** Incluye además las fotos aéreas oficiales (~15–35 MB). Muy recomendable para rutas de montaña sin cobertura.
5. Puedes minimizar la aplicación o bloquear el teléfono; verás el progreso en la barra de notificaciones hasta que aparezca como **Disponible sin conexión**.

---

### Flujo D: Consultar, compartir y gestionar tus Caminos Guardados

**Objetivo:** Tener siempre a mano tus rutas, accesos o puntos de interés favoritos.

![Pantalla de Caminos Guardados](assets/manual_04_guardados.png)

1. Entra en la pestaña **Guardados** <img src="assets/icons/saved.svg" width="18" /> de la barra inferior.
2. Verás cada camino archivado (**1**) con su nombre de paraje, municipio, número de parcela y coordenadas.
3. Usa el icono de **Compartir** (**2**) <img src="assets/icons/share.svg" width="16" /> para enviar los datos por mensajería o el icono de **Eliminar** (**3**) <img src="assets/icons/delete.svg" width="16" /> si ya no lo necesitas.

---

## 4. Ajustes, Personalización y Gestión de Datos

Desde la pestaña **Ajustes** <img src="assets/icons/settings.svg" width="18" /> dispones de dos apartados superiores: **Configuración** (**1**) e **Información y Legal**.

![Pantalla de Ajustes y Configuración](assets/manual_05_ajustes.png)

- **Manual de Usuario (**2**):** Acceso directo a esta guía desde cualquier momento.
- **Capas y Cartografía:** Selecciona el mapa base por defecto (**PNOA Satélite**, **OpenStreetMap Callejero** o **Topográfico**) y ajusta si quieres ver la **Capa Catastro** y su opacidad.
- **Identificación y Memoria Local:** Activa o desactiva **Auto-identificar al desplazarse**, **Inspección al tocar** y **Auto-registrar caminos inspeccionados**.
- **Ajustes de pantalla (**3**):**
  - **Cambio automático día/noche:** Adapta los colores de la app al tema oscuro del teléfono cuando cae la tarde.
  - **Pantalla completa:** Oculta la barra superior del sistema para aprovechar hasta el último milímetro del mapa.
- **Privacidad y borrado de datos (**4**):**
  - En **Memoria local de caminos**, puedes pulsar **Borrar memoria local** para vaciar la caché de caminos identificados en el mapa.
  - En **Descargas > Descargados**, al pulsar **Eliminar** sobre un municipio puedes elegir entre borrar **Sólo el mapa** (para ahorrar espacio manteniendo los caminos) o **Mapa y caminos descargados** (para borrarlo todo).

> [!WARNING]
> Borrar la memoria local o eliminar los caminos de un municipio no afecta a tu lista manual de **Caminos Guardados**, pero tendrás que volver a descargar la zona si la necesitas sin cobertura.

---

## 5. Preguntas Frecuentes (FAQ) y Solución de Problemas

| Problema o duda | Causa probable | Solución práctica |
| :--- | :--- | :--- |
| **No se resaltan los caminos al pulsar *Identificar caminos*** | Estás viendo el mapa desde demasiado lejos o no hay conexión en ese momento. | Acércate hasta ver **Zoom 14.0 o superior** (toca el indicador de zoom arriba a la izquierda) y vuelve a intentarlo. |
| **Al inspeccionar aparece *"No se encontró parcela en este punto"*** | Estás consultando una zona urbana compleja, marítima o fuera del territorio de régimen común (País Vasco y Navarra tienen catastro foral propio). | Prueba a mover ligeramente la retícula hacia el centro del camino rústico o comprueba que estás en territorio cubierto por el Catastro nacional. |
| **El GPS no muestra mi posición exacta** | El permiso de ubicación está denegado o estás en interior sin señal satélite. | Concede el permiso de ubicación en los ajustes de Android, activa la ubicación de alta precisión y sal a cielo abierto. |
| **La descarga de un municipio parece lenta o se detiene** | Estás descargando el paquete completo con fotos satélite en una conexión móvil débil. | Si tienes prisa o pocos datos, elige **Solo caminos y parcelas** (~2–5 MB) o realiza la descarga completa conectado a una red Wi-Fi. |
| **¿Por qué un camino aparece en verde pero en el campo tiene una valla?** | El Catastro refleja la descripción administrativa y tributaria, pero puede haber ocupaciones o restricciones temporales locales. | Respeta la señalización y consulta el Inventario Municipal de Bienes del Ayuntamiento correspondiente en caso de duda. |
