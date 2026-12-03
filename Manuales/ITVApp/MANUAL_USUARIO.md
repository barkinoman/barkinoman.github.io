<div align="center">
  <img src="assets/app_icon.png" alt="Logotipo de ITV Extremadura" width="96" height="96" />
  <h1>Manual de Usuario — ITV Extremadura</h1>
  <p><strong>Tu asistente para encontrar, vigilar y reservar cita previa de ITV en las 10 estaciones públicas de Extremadura.</strong></p>
  <img src="assets/feature_banner.png" alt="Banner ITV Extremadura" width="680" />
</div>

---

## 1. Bienvenida y Resumen

**ITV Extremadura** te ayuda a conseguir cita previa para la Inspección Técnica de Vehículos (ITV) sin tener que entrar constantemente en la web oficial ni esperar delante del ordenador. La aplicación consulta directamente el portal oficial de citas de la Junta de Extremadura, te avisa en cuanto queda un hueco libre que encaje con tus preferencias y, si lo deseas, puede reservar la cita por ti de forma automática.

> [!NOTE]
> Toda la información de tus vehículos, matrículas, datos del titular y justificantes de cita se guarda únicamente en tu propio teléfono. La aplicación no utiliza servidores propios ni comparte tus datos con terceros.

### Requisitos del dispositivo
- **Sistema operativo:** Android 8.0 o superior.
- **Conexión:** Acceso a Internet (Wi-Fi o datos móviles) para consultar las fechas y horas libres en tiempo real.

### Permisos de la aplicación (explicados de forma sencilla)
| Icono | Permiso | ¿Para qué lo usa la aplicación? |
| :---: | :--- | :--- |
| <img src="assets/icons/notifications.svg" width="22" /> | **Notificaciones** | Para enviarte un aviso inmediato cuando aparezca un hueco libre, confirmar una reserva automática y recordarte tu cita 24 horas antes. |
| <img src="assets/icons/monitor.svg" width="22" /> | **Funcionamiento continuo** | Para que el vigilante de citas pueda seguir comprobando huecos cada pocos minutos aunque tengas la pantalla apagada o uses otras aplicaciones. |
| <img src="assets/icons/radar.svg" width="22" /> | **Acceso a Internet** | Para consultar las plazas disponibles en las 10 estaciones oficiales y formalizar tu reserva o anulación. |
| <img src="assets/icons/history.svg" width="22" /> | **Reprogramación tras reinicio** | Para que los recordatorios de tus citas ya confirmadas sigan activos si apagas o reinicias el móvil. |

---

## 2. Primeros Pasos

### 2.1 Instalación y primer acceso
1. Instala **ITV Extremadura** en tu teléfono Android y ábrela desde el icono del menú principal.
2. Al abrirla por primera vez, el sistema te pedirá permiso para enviarte **notificaciones**. Pulsa **Permitir** para no perder ningún aviso de hueco libre o recordatorio.
3. La aplicación escaneará automáticamente las 10 estaciones públicas y te mostrará la pantalla principal **Estaciones ITV Extremadura**.

### 2.2 Recorrido por la pantalla principal

<p align="center">
  <img src="assets/01_estaciones_radar.png" alt="Pantalla principal Estaciones ITV Extremadura" width="320" />
</p>

| N.º | Elemento / Icono | Qué hace |
| :---: | :--- | :--- |
| **1** | <img src="assets/icons/help.svg" width="18" /> <img src="assets/icons/settings_display.svg" width="18" /> <img src="assets/icons/privacy.svg" width="18" /> **Barra superior** | Acceso rápido al **Manual de Usuario (`?`)**, a los **Ajustes de pantalla** (modo claro/oscuro), a **Privacidad y Permisos** y al botón de **Actualizar** todas las estaciones. |
| **2** | <img src="assets/icons/radar.svg" width="18" /> **Tarjetas de estación** | Muestran el nombre de cada estación, su dirección, su horario semanal de apertura de citas y las fechas verdes disponibles en formato `dd-mm-aaaa`. |
| **3** | **Franjas horarias** | Al tocar una fecha disponible, aparecen las horas libres. Toca una hora para abrir el formulario de reserva rápida. |
| **4** | **Barra de navegación inferior** | Permite cambiar en un toque entre las 4 secciones principales: **Estaciones**, **Vehículos**, **Monitor** e **Historial**. |

---

## 3. Guía por Funcionalidades y Flujos Principales

```mermaid
flowchart LR
    A["1. Añade tu vehículo<br/>(Matrícula y caducidad)"] --> B["2. Elige modo de actuación<br/>(Notificar o Auto-Reserva)"]
    B --> C["3. Activa el Monitor<br/>(Comprobación periódica)"]
    C --> D{"¿Hay hueco válido<br/>en tu ventana?"}
    D -- "No" --> C
    D -- "Sí (Modo Notificar)" --> E["Aviso inmediato con botón<br/>Reservar 1-clic"]
    D -- "Sí (Modo Auto-Reserva)" --> F["Reserva automática +<br/>Certificado + Recordatorio 24h"]
```

### 3.1 Consultar estaciones y reservar manualmente
**Objetivo:** Ver qué días y horas hay libres en cualquier estación y reservar al momento.

1. Entra en la pestaña **Estaciones** (<img src="assets/icons/radar.svg" width="16" />).
2. Revisa las tarjetas que muestran la etiqueta verde con días libres. Si acabas de abrir la app, puedes pulsar el icono de **Actualizar** en la esquina superior derecha para volver a comprobar las 10 estaciones.
3. Toca sobre la fecha que te interese (por ejemplo `02-12-2026`) para desplegar las horas disponibles.
4. Pulsa sobre una hora concreta (por ejemplo `10:30`). Se abrirá la ventana **Confirmar Cita ITV**.
5. Si ya tienes un vehículo guardado, sus datos (matrícula, nombre, teléfono y correo) se rellenarán solos; si no, escríbelos y pulsa confirmar.

**Resultado esperado:** Recibirás tu código oficial de reserva y podrás descargar el certificado en tu dispositivo o añadir la cita a tu calendario.

---

### 3.2 Añadir y configurar tus vehículos

<p align="center">
  <img src="assets/02_vehiculos_gestion.png" alt="Pantalla Mis Vehículos" width="320" />
</p>

**Objetivo:** Guardar tu coche, moto o furgoneta para que el sistema busque citas adaptadas a su fecha de caducidad.

1. Toca la pestaña **Vehículos** (<img src="assets/icons/car.svg" width="16" />) en la barra inferior.
2. Pulsa el botón flotante **+ Añadir Vehículo** (indicado con el número **4** en la imagen).
3. Rellena los datos básicos:
   - **Nombre / Alias:** Un nombre fácil de recordar (ej. *Coche Familiar*).
   - **Matrícula:** Sin espacios ni guiones (ej. `1234ABC`).
   - **Tipo de Inspección y Tipo de Vehículo:** Selecciona si es turismo, motocicleta, etc., para que la estación asigne la línea correcta.
   - **Fecha de caducidad de la ITV** y **días de margen previos:** La aplicación calculará automáticamente la ventana de búsqueda óptima hasta el día de caducidad.
4. Configura tus preferencias de búsqueda (indicadas con el número **2**):
   - **Estación preferida** (o todas las estaciones).
   - **Tramo horario** (Cualquiera, Mañanas o Tardes) y días de la semana.
   - **Modo de actuación:**
     - **Solo Notificar:** Te envía una alerta con sonido para que decidas tú.
     - **Auto-Reserva:** Bloquea y confirma la cita automáticamente con los datos del titular que introduzcas.
   - **Auto-optimizar:** Si ya tienes una cita pero aparece otra más cercana a tu fecha de caducidad, anula la anterior y reserva la mejor.
5. Pulsa **Guardar**.

> [!TIP]
> Cuando un vehículo ya tiene **CITA CONFIRMADA** (número **3**), verás una tarjeta verde con la fecha, la hora, la estación y el código oficial. Desde ahí puedes abrir el **Certificado**, **Añadir al Calendario** o **Anular Cita** en un solo toque.

---

### 3.3 Activar el Monitor en segundo plano

<p align="center">
  <img src="assets/03_monitor_actividad.png" alt="Pantalla Monitor y Actividad" width="320" />
</p>

**Objetivo:** Dejar que la aplicación vigile las citas por ti de forma automática.

1. Abre la pestaña **Monitor** (<img src="assets/icons/monitor.svg" width="16" />).
2. Activa el interruptor principal **Servicio en Segundo Plano** (número **1**). Verás una notificación permanente discreta en tu móvil confirmando que el vigilante está activo.
3. Elige la **Frecuencia de comprobación** (número **2**): `1 min`, `2 min`, `3 min`, `5 min`, `10 min` o `15 min`.
4. Opcionalmente, activa **Solo en día de apertura** (número **3**) si quieres concentrar las búsquedas en los días y horas en los que cada estación abre nuevas semanas de citas.
5. Si quieres hacer una prueba puntual sin esperar al siguiente ciclo, pulsa **Comprobar disponibilidad ahora** (número **4**).

#### Horario semanal de apertura de las 10 estaciones oficiales
| Estación | Día y hora de apertura | Estación | Día y hora de apertura |
| :--- | :--- | :--- | :--- |
| **Plasencia** | Lunes a las 09:00 h | **Coria** | Miércoles a las 12:00 h |
| **Navalmoral de la Mata** | Lunes a las 12:00 h | **Villanueva de la Serena** | Jueves a las 09:00 h |
| **Cáceres** | Martes a las 09:00 h | **Moraleja** | Jueves a las 12:00 h |
| **Trujillo** | Martes a las 12:00 h | **Mérida** | Viernes a las 09:00 h |
| **Badajoz** | Miércoles a las 09:00 h | **Zafra** | Viernes a las 12:00 h |

> [!IMPORTANT]
> Cuando el monitor detecta huecos libres para tus vehículos activos, el icono de la aplicación en tu móvil puede mostrar un globo numérico con el total de citas disponibles encontradas.

---

### 3.4 Consultar el Historial de Comprobaciones

<p align="center">
  <img src="assets/05_historial_eventos.png" alt="Pantalla Historial de Comprobaciones" width="320" />
</p>

**Objetivo:** Revisar todo lo que ha ocurrido mientras el monitor estaba funcionando.

1. Entra en la pestaña **Historial** (<img src="assets/icons/history.svg" width="16" />).
2. Usa el buscador superior (número **1**) para filtrar por nombre de estación, matrícula o texto.
3. Utiliza los botones de filtro (número **2**) para ver **Todos**, solo **Huecos**, **Reservas** o **Errores**.
4. Cada tarjeta (número **3**) muestra la fecha y hora exacta en formato `dd-mm-aaaa` junto con el detalle del evento.

---

## 4. Ajustes, Privacidad y Gestión de Datos

### 4.1 Ajustes de pantalla y tema visual

<p align="center">
  <img src="assets/04_ajustes_pantalla.png" alt="Diálogo Ajustes de pantalla" width="320" />
</p>

Puedes abrir **Ajustes de pantalla** pulsando el icono <img src="assets/icons/settings_display.svg" width="16" /> en la barra superior de las pantallas principales:
- **Indicador de estado (1):** Te muestra si tienes el **Tema fijo 24 h activo** o el **Cambio automático activo**.
- **Cambio automático día/noche (2):** Si lo activas, la aplicación seguirá el modo claro u oscuro de tu teléfono. Si lo dejas desactivado, puedes elegir manualmente si prefieres el **Modo oscuro manual** fijo todo el día.
- **Manual de Usuario y Ayuda (3):** Acceso directo a esta misma guía integrada dentro de la aplicación.

### 4.2 Privacidad y eliminación de datos
Desde el icono de escudo (<img src="assets/icons/privacy.svg" width="16" />) puedes consultar la política de privacidad y abrir los ajustes de permisos de Android.
- **Borrar un vehículo:** Pulsa el icono de papelera en la tarjeta del vehículo.
- **Limpiar el historial:** Pulsa el icono de limpieza en la barra superior de **Monitor** o **Historial**.
- **Borrado total:** Si desinstalas la aplicación o borras sus datos desde los ajustes del teléfono, toda tu información se elimina por completo.

---

## 5. Preguntas Frecuentes (FAQ) y Solución de Problemas

<details>
<summary><strong>El monitor está activo pero no me llegan notificaciones</strong></summary>

1. Comprueba en los ajustes de tu teléfono que el permiso de **Notificaciones** está activado para **ITV Extremadura**.
2. En algunos teléfonos (Samsung, Xiaomi, Huawei), el ahorro de batería agresivo puede pausar las apps en segundo plano. Desactiva las restricciones de batería para **ITV Extremadura** en *Ajustes del teléfono > Aplicaciones > ITV Extremadura > Batería*.
3. Verifica que el vehículo tenga el interruptor de vigilancia **activo** y que su ventana de fechas (margen antes de la caducidad) incluya las fechas actuales.

</details>

<details>
<summary><strong>El escaneo dice que no hay huecos aunque sé que hay citas en otra semana</strong></summary>

La aplicación filtra los resultados según la **fecha de caducidad** y los **días de margen previos** que hayas configurado en tu vehículo. Si hay citas disponibles antes de esa ventana, edita el vehículo y amplía el margen de días previos para que las incluya.

</details>

<details>
<summary><strong>¿Cómo funciona la Auto-Reserva y qué datos necesita?</strong></summary>

Para que la aplicación pueda confirmar una cita automáticamente en tu nombre, debes introducir en la ficha del vehículo el **nombre del titular**, un **teléfono** y un **correo electrónico** válidos, igual que exige el portal oficial de la Junta de Extremadura.

</details>

<details>
<summary><strong>¿Cómo anulo una cita que ya he reservado?</strong></summary>

Ve a la pestaña **Vehículos**, localiza la tarjeta verde de **Cita Confirmada** y pulsa el botón de anulación. La aplicación comunicará la anulación directamente al portal oficial usando tu matrícula y código de reserva, y cancelará el recordatorio de 24 horas.

</details>

---

> [!NOTE]
> **Nota sobre las imágenes de este manual:** Las capturas incluidas en `docs/assets/` son maquetas visuales de alta fidelidad generadas con la paleta corporativa oficial y los textos exactos de la aplicación. Si deseas sustituirlas por capturas tomadas directamente desde un teléfono físico, reemplaza los archivos `01_estaciones_radar.png` a `05_historial_eventos.png` en `docs/assets/` manteniendo el mismo nombre.
