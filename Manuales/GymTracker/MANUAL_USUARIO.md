![Banner oficial de GymTracker](assets/feature_banner.png)

<p align="center">
  <img src="assets/app_icon.png" alt="Icono oficial de GymTracker" width="88" />
</p>

# Manual de Usuario Final — GymTracker

**Versión de referencia:** 1.0 · **Idioma:** Español · **Plataforma:** Android 8.0 o superior

---

## 1. Bienvenida y resumen

### ¿Qué es GymTracker y qué problema resuelve?
**GymTracker** es tu cuaderno digital de entrenamiento de fuerza para Android. Está pensado para personas que entrenan en el gimnasio o en casa y quieren dejar atrás el papel o las notas sueltas del móvil: te permite seguir tus rutinas paso a paso, anotar pesos y repeticiones en segundos, controlar automáticamente tus descansos y comprobar con claridad si estás progresando semana a semana.

Todo funciona **sin necesidad de conexión a internet ni registro de cuenta**: tus entrenamientos, rutinas y marcas personales se guardan directamente en tu teléfono con total privacidad.

### Requisitos del sistema y permisos necesarios
* **Dispositivo compatible:** Teléfono o tableta con **Android 8.0 o superior**.
* **Conexión a internet:** No es necesaria para entrenar ni consultar tu historial. Solo se utiliza si decides desbloquear **GymTracker Pro** a través de Google Play.

| Permiso solicitado | ¿Para qué se usa? | ¿Es obligatorio? |
| :--- | :--- | :--- |
| **Notificaciones** | Mostrar el cronómetro de entrenamiento y la cuenta atrás de descanso en la barra superior o pantalla de bloqueo cuando sales de la app. | Recomendado |
| **Vibración** | Avisarte con una vibración discreta al terminar el tiempo de descanso entre series. | Opcional |
| **Mantener pantalla encendida** | Evitar que la pantalla se apague mientras entrenas (función Pro configurable en Ajustes). | Opcional |
| **Compras en Google Play** | Gestionar el desbloqueo único de GymTracker Pro si decides activarlo. | Solo si compras Pro |
| **Acceso a carpeta elegida** | Guardar copias de seguridad automáticas en la carpeta de tu teléfono o nube local que tú selecciones. | Solo si configuras copia externa |

> [!NOTE]
> **Privacidad garantizada:** GymTracker no recopila datos personales, no muestra publicidad y no envía tus entrenamientos a servidores externos.

---

## 2. Primeros pasos

### Instalación y acceso inicial
1. Instala **GymTracker** en tu teléfono Android y ábrela desde el icono de la pantalla de inicio.
2. En el primer acceso entrarás directamente al panel principal **Entrenar**, sin formularios de registro ni contraseñas.
3. Si tu teléfono te pide permiso para **mostrar notificaciones** al iniciar tu primer entrenamiento, acéptalo para poder ver y controlar el descanso desde la pantalla de bloqueo.

### Recorrido por la pantalla principal (*Entrenar*)

En la parte inferior dispones de **5 pestañas fijas** para moverte por toda la aplicación:

| Icono | Pestaña | Para qué sirve |
| :---: | :--- | :--- |
| ![Entrenar](assets/icons/ic_entrenar.svg) | **Entrenar** | Pantalla de inicio para lanzar una sesión libre o iniciar/editar tus rutinas. |
| ![Estadísticas](assets/icons/ic_estadisticas.svg) | **Estadísticas** | Gráficas de progreso, volumen acumulado y reparto por grupo muscular. |
| ![Historial](assets/icons/ic_historial.svg) | **Historial** | Listado y calendario de sesiones completadas y semáforo de volumen/fatiga. |
| ![Ejercicios](assets/icons/ic_ejercicios.svg) | **Ejercicios** | Catálogo completo con buscador, favoritos, imágenes y ejercicios propios. |
| ![Ajustes](assets/icons/ic_ajustes.svg) | **Ajustes** | Personalización visual, idioma, temporizadores y copias de seguridad. |

![Pantalla principal Entrenar con elementos numerados](assets/mockup_inicio_entrenar.png)

1. **Resumen rápido y Ayuda (`?`):** Muestra cuántos entrenamientos has completado en total y el volumen acumulado (`kg` o `lb`). El icono **`?`** de la barra superior abre este manual online directamente en GitHub.
2. **Botón `+ Entrenamiento Vacío`:** Inicia una sesión libre desde cero para ir añadiendo ejercicios sobre la marcha.
3. **Mis Rutinas:** Tarjetas con tus rutinas listas para empezar. Pulsa **Iniciar** para cargar todos sus ejercicios y series al instante, o toca el icono de edición de la rutina para modificarla.
4. **Barra de reanudación (`En curso`) y persistencia tras cerrar la app:** Si minimizas un entrenamiento activo para consultar otras pestañas, esta barra naranja permanece abajo para volver con un toque (**`Reanudar >`**) sin perder el cronómetro. Además, si cierras la aplicación por completo sin haber guardado ni descartado tu entrenamiento, GymTracker conserva automáticamente tu progreso (series, notas, cronómetro y descanso en curso) y te muestra un diálogo al volver a abrir la app para **Retomar**, **Descartar** o dejarlo para **Más tarde**.

---

## 3. Guía por funcionalidades y flujos principales

```mermaid
flowchart LR
    A["Elegir rutina o Entrenamiento Vacío"] --> B["Registrar peso y reps"]
    B --> C{"¿Serie tipo S (Superserie)?"}
    C -->|"No"| D["Arranca Temporizador de Descanso"]
    C -->|"Sí"| E["Pasa a la siguiente serie sin pausa"]
    D -->|"Termina o pulsas Listo/Saltar"| F["Barra Tiempo en serie"]
    B -->|"Pulsar Finalizar"| G["Resumen final y guardado en Historial"]
```

### 3.1 Crear o editar una rutina
* **Objetivo:** Preparar una plantilla reutilizable con tus ejercicios habituales.
* **Pasos:**
  1. En la pestaña ![Entrenar](assets/icons/ic_entrenar.svg) **Entrenar**, pulsa el botón para crear una nueva rutina (o el icono de edición en una existente).
  2. Escribe el **nombre de la rutina** y ajusta el **descanso por defecto** (en segundos).
  3. Activa o desactiva la opción de **precargar datos anteriores** al iniciar la rutina.
  4. Pulsa **Añadir ejercicio**, filtra por grupo muscular o ![Favorito](assets/icons/ic_favorito.svg) **Favoritos**, y selecciona los ejercicios deseados.
  5. Ajusta el número de series y repeticiones objetivo de cada ejercicio. Si necesitas cambiar el orden dentro de la rutina, arrastra desde su tirador lateral (`≡`).
  6. Pulsa **Guardar**.
* **Resultado esperado:** La rutina aparece en **Mis Rutinas** lista para iniciarse con un toque.

> [!IMPORTANT]
> En la versión gratuita puedes mantener hasta **3 rutinas activas** simultáneamente. Con **GymTracker Pro** las rutinas son ilimitadas.

---

### 3.2 Registrar un entrenamiento activo
* **Objetivo:** Anotar cada serie con precisión mientras entrenas.

![Pantalla de entrenamiento activo real](assets/screen_entreno_activo.jpg)

* **Pasos:**
  1. Pulsa **Iniciar** en una rutina (o **`+ Entrenamiento Vacío`** y luego **`+ Añadir Ejercicio a la sesión`**).
  2. En la barra superior verás el **cronómetro total**, una fina línea naranja de progreso (**barra de ritmo**) que compara tu tiempo con el de la última sesión de esa rutina, y el botón para alternar entre **vista Lista** y **vista Carrusel**. Además, el **botón flotante en la esquina inferior izquierda** te permite abrir el panel de descanso manualmente sin estorbar al escribir, y el icono de la app en tu escritorio muestra un **globo/badge** con los ejercicios restantes mientras entrenas.
  3. En cada tarjeta de ejercicio puedes usar los botones rápidos:
     * ![Sustituir](assets/icons/ic_swap.svg) **Sustituir:** Cambia el ejercicio por otro equivalente o favorito manteniendo tus series.
     * ![Copiar](assets/icons/ic_copiar.svg) **Copiar anterior:** Rellena automáticamente los pesos y repeticiones de tu última sesión (previa confirmación).
     * ![Historial](assets/icons/ic_historial.svg) **Historial del ejercicio:** Muestra tus últimas marcas de ese ejercicio sin salir del entrenamiento.
     * **`+ Serie`:** Añade una serie adicional al ejercicio.
  4. Toca las celdas de **KG/LB** y **REPS** para introducir tu marca y pulsa el botón ![Completar](assets/icons/ic_check.svg) **OK** (o el botón verde **`✓`** del teclado numérico) al terminar la serie.
* **Qué ocurre al completar:** La fila se ilumina en verde, se comprueba si has batido un **Récord Personal (PR)**, se guarda el **tiempo en serie** efectivo y se inicia el temporizador de descanso (salvo en series marcadas como `S`).

![Diálogo de confirmación para precargar datos anteriores](assets/screen_precarga_dialogo.jpg)

> [!TIP]
> **Modo Serie Activa Vertical:** Si activas esta opción en *Ajustes → Entrenamiento*, la serie que te toca hacer ahora se mostrará en un panel amplio justo en su posición natural entre las series ya completadas y las pendientes.

---

### 3.3 Tipos de serie y gestos rápidos

Pulsa sobre el número de la columna **`SET`** (izquierda de cada fila) para asignar un tipo especial de serie:

| Insignia | Tipo de serie | Comportamiento |
| :---: | :--- | :--- |
| **1, 2, 3…** | **Normal** | Serie estándar incluida en el volumen y en las métricas de fatiga. |
| **W** *(azul)* | **Calentamiento** | Se excluye automáticamente del cálculo de fatiga semanal (MAV/MRV). |
| **D** *(morado)* | **Drop Set** | Serie descendente marcada visualmente en la tabla e historial. |
| **F** *(rojo)* | **Al Fallo** | Indica esfuerzo máximo hasta el fallo concéntrico. |
| **S** *(ámbar)* | **Superserie** | Enlaza directamente con la siguiente serie **sin arrancar descanso automático**. |

**Gestos deslizantes en cualquier fila de serie:**
* **Desliza hacia la derecha (→):** Abre el cuadro para escribir o editar una **nota en esa serie**. Las series que tengan nota guardada mostrarán el mismo icono naranja de notas en las pantallas de **Histórico de ejercicio** y **Sesiones**, donde podrás pulsar para leerla o editarla en cualquier momento.
* **Desliza hacia la izquierda (←):** Abre la confirmación para **eliminar esa serie**.

---

### 3.4 Teclado numérico, RPE, Calculadora de Discos y 1RM

![Teclado numérico personalizado con herramientas](assets/mockup_teclado_discos_1rm.png)

Al tocar el peso o las repeticiones en la tabla de series se abre siempre el **Teclado numérico personalizado** integrado (manteniendo visible en todo momento la columna **`ANTERIOR`** con tu última marca):

1. **Botón `Discos`** ![Discos](assets/icons/ic_discos.svg) *(en ejercicios con barra)*: Elige el tipo de barra (20 kg, 15 kg, 10 kg o 0 kg) y visualiza qué discos cargar en cada lado. Al pulsar aplicar, el peso se actualiza al instante.
2. **Botón `1RM`:** Calcula tu repetición máxima estimada y muestra una tabla de equivalencias (1RM a 12RM) y porcentajes (100 % a 50 %); toca cualquier valor para aplicarlo.
3. **Selector `RPE`:** Elige tu esfuerzo percibido (`6` a `10`); se aplica al instante y aparece como un pequeño indicador sobre la casilla de repeticiones.
4. **Botones `+` / `−` y `✓`:** Ajustan el valor según el incremento configurado del ejercicio (por ejemplo `±2.5 kg`) o `±1` en repeticiones. El botón verde **`✓`** (igual al de cada serie individual) confirma y completa directamente la serie activa sin tener que cerrar el teclado; también puedes ocultar el teclado en cualquier momento con el botón **Atrás** de tu teléfono.

---

### 3.5 Barra "Tiempo en serie" y Temporizador de Descanso

* **Temporizador de Descanso (dos modos intercambiables):**
  * **Modo Minimalista:** Muestra una barra compacta con la cuenta atrás justo debajo de la serie que acabas de completar. Toca la barra si quieres abrir el panel completo para ajustar el tiempo.
  * **Bottom Sheet (panel completo):** Permite sumar **+30 segundos**, **Pausar/Reanudar**, elegir los tiempos predefinidos visibles (`30s`, `60s`, `90s`, `120s`, `150s`, `180s`, configurables individualmente desde *Ajustes → Temporizadores*), bloquear los controles con el candado o pulsar **Listo** para saltar el descanso. Si pulsas la **`✕`**, se minimiza al modo minimalista sin detener el reloj.

<p align="center">
  <img src="assets/screen_descanso_minimalista.jpg" alt="Temporizador en modo minimalista bajo la serie" width="260" />
  &nbsp;&nbsp;
  <img src="assets/mockup_temporizador_sheet.png" alt="Panel completo Bottom Sheet del temporizador" width="260" />
</p>

* **Barra "Tiempo en serie":** Al terminar el descanso (o pulsar `Listo`/`Saltar`), aparece bajo la serie pendiente la barra **"Tiempo en serie"** midiendo el tiempo efectivo de ejecución hasta que completes la serie (su duración queda guardada en cada serie). Desde *Ajustes → Temporizadores* puedes elegir su tamaño entre **Compacta** o **Minimalista** (igualada a la barra de descanso).

![Barra Tiempo en serie bajo la serie pendiente](assets/screen_tiempo_en_serie.jpg)

---

### 3.6 Finalizar entrenamiento y Récords Personales (PR)
* Si **superas estrictamente un récord histórico previo** en un ejercicio (mayor peso, o más repeticiones con el mismo peso máximo), aparecerá un **aviso flotante en la parte superior** y una **`R`** naranja junto al número de serie.
* Si repites esa misma marca récord en varias series del mismo ejercicio, la insignia **`R`** se mostrará únicamente en la **primera serie** donde superaste el récord. En ejercicios sin marcas históricas previas no se muestra `R`.
* Cuando termines todos los ejercicios, pulsa **Finalizar** (botón verde superior derecho), añade opcionalmente notas de la sesión y confirma.
* **Resultado esperado:** Se muestra el resumen final (duración total, tiempo efectivo, tiempo de descanso, volumen movido y series completadas) y la sesión queda guardada en tu **Historial**.

---

### 3.7 Estadísticas, Historial y Fatiga (RP)

* **Pestaña ![Estadísticas](assets/icons/ic_estadisticas.svg) Estadísticas:**
  1. Selecciona el rango temporal (`1`) en la parte superior: **Semana**, **1 Mes**, y con **Pro** también **3 Meses** o **Todo**.
  2. Revisa el resumen de sesiones y volumen (`2`), la gráfica de evolución semanal (`3`) y el reparto porcentual por grupo muscular.
  3. Consulta los paneles adicionales de **Constancia y Rachas** (racha actual y mejor racha semanal), **Densidad y Ejecución** (`kg/min` o `lb/min` y tiempo medio por serie), **Progresión por Ejercicio** (**1RM** y **Tonelaje** para todos tus ejercicios con ≥2 sesiones), **Distribución de Repeticiones** (Fuerza `1–5`, Hipertrofia `6–12`, Resistencia `13+`) y **Tiempo Efectivo vs Descanso**.

* **Pestaña ![Historial](assets/icons/ic_historial.svg) Historial:**
  1. Cambia entre las 3 subpestañas (`1`): **Sesiones** (en vista **Listado** o **Calendario**), **Ejercicios** y **Métricas**. En **Sesiones** puedes eliminar una sesión completada con confirmación previa (recalculando automáticamente tus récords).
  2. En **Métricas** (`2`) puedes consultar el **Semáforo de Volumen Semanal (RP)** por grupo muscular: **MV** (Mantenimiento), **MEV** (Mínimo Efectivo), **MAV** (Óptimo) y **MRV** (Máximo Recuperable). Las series `W` de calentamiento se excluyen automáticamente para no distorsionar la fatiga.
  3. Toca cualquier sesión guardada (`3`) o despliega un ejercicio en **Ejercicios** (así como en **Historial del ejercicio** dentro del entrenamiento activo o en la ficha técnica del ejercicio) para revisar su detalle completo con una tabla unificada. Cada serie incluye un **icono de notas** (resaltado en **naranja** cuando ya tiene nota guardada y atenuado cuando está vacía) y **puedes pulsar sobre cualquier fila de serie** para desplegar su **tiempo en serie**, tipo de serie y el texto completo de la nota.

<p align="center">
  <img src="assets/mockup_estadisticas.png" alt="Pestaña Estadísticas con filtros y gráficas" width="260" />
  &nbsp;&nbsp;
  <img src="assets/mockup_historial_metricas.png" alt="Pestaña Historial y Métricas de fatiga RP" width="260" />
</p>

---

### 3.8 Catálogo de Ejercicios y Favoritos

* **Pestaña ![Ejercicios](assets/icons/ic_ejercicios.svg) Ejercicios:**
  1. Usa el buscador superior para encontrar ejercicios por nombre o material (funciona tanto en español como en inglés).
  2. Toca el filtro ![Favorito](assets/icons/ic_favorito.svg) **Favoritos** para ver al instante tus ejercicios marcados con estrella, o filtra por grupo muscular.
  3. Pulsa el botón **`+`** inferior derecho para crear un ejercicio personalizado (hasta 10 en Free, ilimitados en Pro).
  4. Toca cualquier ejercicio para abrir su **ficha técnica**: incluye **3 estilos de imagen** (*Foto Real*, *Anatomía Muscular* e *Infografía Técnica*), instrucciones paso a paso, notas de ajuste de máquina, incremento de peso **`Por defecto:`** (`1`, `1.25`, `2`, `2.5`, `5` o personalizado) y su historial de marcas.

![Pestaña Ejercicios con filtro Favoritos](assets/screen_ejercicios_favoritos.jpg)

---

## 4. Ajustes, perfil y gestión de datos

En la pestaña ![Ajustes](assets/icons/ic_ajustes.svg) **Ajustes** (*Configuración*), puedes filtrar las opciones mediante las pestañas superiores (**Todos**, **Apariencia**, **Idioma**, **Temporizadores**, **Alertas**, **Entrenamiento**, **Pantalla e imágenes**, **Copia de Seguridad**):

| Apartado | Qué puedes configurar |
| :--- | :--- |
| **Apariencia** | Alternar entre tema **Oscuro** y **Claro**, y activar o desactivar el **Cambio automático día/noche**. |
| **Idioma** | Elegir entre **Predeterminado del sistema**, **Español** o **English** al instante, sin reiniciar la app. |
| **Temporizadores** | Activar el **inicio automático del descanso**, elegir su visualización por defecto (**Bottom sheet** o **Modo minimalista**), fijar la duración base (`30s` a `180s` o un valor personalizado en segundos), activar/ocultar la **barra "Tiempo en serie"** y elegir su tamaño (**Compacta** o **Minimalista**), y pulsar el **icono de ojo (`👁️`) debajo de cada chip de tiempo** para mostrar u ocultar individualmente cada chip en la barra del temporizador de descanso. |
| **Alertas** | Activar o silenciar el **sonido** y la **vibración** al terminar el descanso, y configurar la **alerta de tiempo en serie** con un sonido distinto al alcanzar los segundos configurados (con botón de prueba). |
| **Entrenamiento** | Elegir vista por defecto (**Lista** o **Carrusel**), tarjetas expandidas al iniciar, **ocultar imágenes al iniciar rutina**, resumen final, precarga automática de la siguiente serie, **Modo serie activa vertical**, atenuación de ejercicios completados y unidad de peso (**`kg`** / **`lb`**). |
| **Pantalla e imágenes** | Precarga rápida de imágenes, **Mantener pantalla encendida** *(Pro)* y **Modo inmersivo** (pantalla completa). |

### Copias de seguridad, privacidad y borrado de datos

* **Copia de seguridad manual (todos los usuarios):**
  1. Ve a *Ajustes → Copia de Seguridad*.
  2. Pulsa **Exportar** para guardar un archivo JSON completo en tu teléfono (incluye entrenamientos, rutinas, orden de ejercicios, ejercicios ocultos, favoritos y todos tus ajustes).
  3. Para restaurar en el mismo móvil o en otro nuevo, elige el formato (**Automático**, **GymTracker** o **GymRun**) y pulsa **Importar** (situado junto a **Exportar**). Se restaurarán tus rutinas, historial, ajustes y ejercicios favoritos.
* **Copia de seguridad automática ![Pro](assets/icons/ic_pro.svg) (GymTracker Pro):**
  * Activa la copia silenciosa **tras finalizar cada entrenamiento** y/o con frecuencia periódica (**Diaria** o **Semanal**).
  * Configura cuántas copias conservar (**3**, **5** o **10**; las más antiguas se rotan automáticamente).
  * Funciona de forma **híbrida**: siempre guarda copia segura dentro de la app y, si eliges una carpeta externa en tu dispositivo, también guarda allí una réplica automática.
  * Desde la lista **Copias recientes** puedes **Restaurar** o **Compartir** cualquiera de ellas con un toque.

<p align="center">
  <img src="assets/screen_ajustes_backup_manual.jpg" alt="Copia de seguridad manual e importación" width="260" />
  &nbsp;&nbsp;
  <img src="assets/screen_ajustes_backup_auto.jpg" alt="Copia de seguridad automática Pro" width="260" />
</p>

> [!WARNING]
> **Restablecer datos:** En la tarjeta inferior de privacidad dispones del botón **Restablecer todos los datos**. Esta acción borra de forma irreversible tus entrenamientos, rutinas personalizadas y marcas locales. Realiza siempre una copia de seguridad antes de usarla.

---

### Comparativa: GymTracker Free vs. GymTracker Pro

| Característica | Versión Gratuita (Free) | GymTracker Pro *(Pago único 4,99 €)* |
| :--- | :---: | :---: |
| **Entrenamientos diarios** | Ilimitados | Ilimitados |
| **Catálogo de ejercicios e imágenes** | Completo (3 estilos) | Completo (3 estilos) |
| **Temporizador de descanso y alertas** | Completo | Completo |
| **Récords Personales (PR) y 1RM** | Incluido | Incluido |
| **Copia de seguridad manual** | Incluida | Incluida |
| **Copia de seguridad automática híbrida** | — | **Incluida (tras entrenar / periódica + carpeta externa)** |
| **Rutinas activas** | Hasta 3 | **Ilimitadas** |
| **Ejercicios personalizados** | Hasta 10 | **Ilimitados** |
| **Historial de sesiones** | Últimos 30 días | **Ilimitado de por vida** |
| **Estadísticas avanzadas** | Semana y 1 Mes | **3 Meses y Todo** |
| **Autorelleno inteligente de series** | Manual | **Automático** |
| **Mantener pantalla encendida** | — | **Incluido** |
| **Semáforo completo de fatiga (RP)** | Básico | **MV, MEV, MAV y MRV completos** |

---

## 5. Preguntas frecuentes (FAQ) y solución de problemas

| Problema o duda | Causa probable | Cómo resolverlo paso a paso |
| :--- | :--- | :--- |
| **No oigo ni veo la notificación de descanso cuando bloqueo el móvil.** | Permiso de notificaciones denegado o modo ahorro de batería agresivo. | 1. Abre los Ajustes de Android → *Aplicaciones → GymTracker → Notificaciones* y actívalas.<br>2. En *Ajustes → Alertas* de GymTracker verifica que **Sonido** y **Vibración** estén encendidos.<br>3. En batería de Android, selecciona *Sin restricciones* para GymTracker. |
| **Al completar una serie con la insignia `S` no arranca el descanso.** | Es el comportamiento esperado de las **Superseries (`S`)**. | Toca la insignia `S` de la serie y cámbiala a **Normal** si quieres que arranque el descanso automático al finalizarla. |
| **Se me cerró la app a mitad de una rutina, ¿perdí el entrenamiento?** | La app se cerró sin guardar ni descartar la sesión en curso. | No pierdes nada: vuelve a abrir **GymTracker** y aparecerá automáticamente un diálogo de **Entrenamiento en curso** para **Retomar** la sesión conservando tus series, notas, tiempo transcurrido y descanso activo. |
| **¿Cómo paso mis datos y favoritos a un teléfono nuevo?** | Los datos se guardan solo en tu dispositivo actual. | 1. En el móvil antiguo ve a *Ajustes → Copia de Seguridad* y pulsa **Exportar**.<br>2. Pasa el archivo JSON al móvil nuevo.<br>3. En el móvil nuevo ve a *Ajustes → Copia de Seguridad* y pulsa **Importar**. |
| **Compré GymTracker Pro o cambié de móvil y no se activa.** | Google Play aún no ha sincronizado la compra con el nuevo dispositivo. | Asegúrate de tener la misma cuenta de Google en Play Store, abre el diálogo **★ Pro** desde la pantalla **Entrenar** o **Ajustes** y pulsa **Restaurar compras**. |

---

## Nota sobre las capturas y recursos gráficos

* **Capturas reales de dispositivo (`screen_*.jpg`):** Las pantallas de entrenamiento activo, diálogo de precarga, barra *Tiempo en serie*, descanso minimalista, filtro de favoritos y configuración de copias de seguridad corresponden a **capturas reales** tomadas sobre la aplicación en un dispositivo Android.
* **Maquetas de alta fidelidad (`mockup_*.png`):** Las vistas de inicio (*Entrenar*), *Estadísticas*, *Historial y Métricas RP*, *Teclado numérico personalizado* y *Bottom Sheet del temporizador* son **maquetas visuales de alta fidelidad** generadas fielmente con la paleta, tipografía y textos reales de la app (con badges numerados para guiar la lectura), al no disponer de un emulador activo en el entorno de compilación.
* **Cómo sustituir una maqueta por una captura en vivo:** Si deseas reemplazar cualquiera de las maquetas en el futuro, toma una captura de pantalla desde tu teléfono o emulador, guárdala en `docs/assets/` con el mismo nombre de archivo (o actualiza su ruta en `docs/MANUAL_USUARIO.md`).
