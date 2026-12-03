<p align="center">
  <img src="assets/app_icon.png" alt="Icono oficial de FirmaDoc PDF" width="96" />
</p>

# Manual de Usuario — FirmaDoc PDF

![Banner oficial de FirmaDoc PDF](assets/feature_banner.png)

**Versión de la aplicación:** 1.0.2  
**Plataforma:** Android 7.0 o superior  
**Dirigido a:** Ciudadanos, profesionales, autónomos, funcionarios y empleados públicos que necesitan firmar documentos PDF de forma rápida, visual y con validez legal desde su móvil.

---

## Tabla de contenidos

1. [Bienvenida y resumen](#1-bienvenida-y-resumen)
2. [Primeros pasos](#2-primeros-pasos)
3. [Guía por funcionalidades y flujos principales](#3-guía-por-funcionalidades-y-flujos-principales)
4. [Ajustes, personalización y privacidad](#4-ajustes-personalización-y-privacidad)
5. [Preguntas frecuentes (FAQ) y solución de problemas](#5-preguntas-frecuentes-faq-y-solución-de-problemas)
6. [Origen de los recursos gráficos y capturas en vivo](#6-origen-de-los-recursos-gráficos-y-capturas-en-vivo)

---

## 1. Bienvenida y resumen

**FirmaDoc PDF** te permite firmar documentos PDF directamente desde tu teléfono o tableta Android utilizando tu certificado digital oficial (como el certificado de la **FNMT**, **DNIe**, certificado corporativo, de **Funcionario / Empleado Público** o de **Pseudónimo**).

### ¿Qué problema resuelve?
Olvídate de imprimir documentos, firmarlos a mano y volver a escanearlos, o de depender de un ordenador. Con **FirmaDoc PDF** puedes:

- **Estampar una firma visible** con tu rúbrica dibujada o sello, nombre, fecha, motivo y ubicación, exactamente en el lugar del documento que elijas.
- **Garantizar la validez legal y criptográfica** de cada documento según los estándares europeos e internacionales (eIDAS y PAdES), equivalente a los visores de escritorio como Adobe Acrobat Reader.
- **Firmar varios documentos a la vez** (firma por lotes) en cuestión de segundos.
- **Bloquear el PDF tras firmar** para impedir que nadie pueda añadir anotaciones o modificar el documento después de tu firma.
- **Trabajar con privacidad total:** todo el proceso ocurre dentro de tu dispositivo. Tus documentos, certificados y contraseñas nunca salen de tu teléfono.

### Requisitos del dispositivo
- **Sistema operativo:** Android 7.0 o superior.
- **Certificado digital:** Un certificado instalado en tu dispositivo Android o un archivo de certificado en formato `.p12` o `.pfx` con su contraseña.
- **Permisos:** FirmaDoc PDF **no solicita permisos invasivos** (no pide acceso a tu cámara, ubicación ni a toda la memoria del teléfono). Solo utiliza el selector oficial de archivos de Android cuando tú eliges un documento, una imagen o un certificado.

> [!NOTE]
> **Privacidad garantizada 100 % local:** FirmaDoc PDF no utiliza servidores externos, no tiene publicidad y no recopila datos de uso ni ubicación.

---

## 2. Primeros pasos

### 2.1. Instalación y apertura inicial

1. Descarga e instala **FirmaDoc PDF** en tu dispositivo Android.
2. Toca el icono de **FirmaDoc PDF** en tu pantalla de inicio o cajón de aplicaciones.
3. Tras la pantalla de carga inicial, accederás directamente a la pantalla principal (**FirmaDoc PDF**). No necesitas crear una cuenta ni iniciar sesión con correo electrónico.

> [!TIP]
> **Abre documentos desde cualquier app:** También puedes abrir un PDF directamente desde tu correo electrónico, WhatsApp o gestor de archivos tocando el archivo y seleccionando **Abrir con...** > **FirmaDoc PDF**.

### 2.2. Configura tu primer certificado digital

Antes de firmar tu primer documento, te recomendamos seleccionar tu certificado digital desde la pantalla principal. La aplicación lo recordará automáticamente para futuras firmas.

Tienes dos formas de hacerlo en la tarjeta **Certificados Digitales**:

- **Opción A — Usar un certificado ya instalado en tu móvil:**
  1. Toca el botón **Elegir del almacén de Android**.
  2. El sistema Android te mostrará la lista de certificados instalados en tu dispositivo.
  3. Selecciona tu certificado y confirma con **Seleccionar** o **Permitir**.

- **Opción B — Importar un archivo `.pfx` o `.p12`:**
  1. Toca el botón **Importar .pfx / .p12**.
  2. Busca y selecciona tu archivo de certificado en las carpetas de tu teléfono.
  3. En la ventana **Introduce la contraseña del certificado**, escribe tu clave en el campo **Contraseña** y pulsa **Aceptar**.

```mermaid
flowchart LR
    A["Abrir FirmaDoc PDF"] --> B{"¿Tienes certificado<br/>en el móvil?"}
    B -- "Sí, ya instalado" --> C["Pulsa 'Elegir del almacén de Android'"]
    B -- "No, tengo un archivo .p12 / .pfx" --> D["Pulsa 'Importar .pfx / .p12'"]
    D --> E["Introduce la contraseña y pulsa 'Aceptar'"]
    C --> F["Certificado 'Activo / Predeterminado'"]
    E --> F
```

Cuando el certificado quede cargado correctamente, verás el estado en verde **Activo / Predeterminado** junto con tu nombre, número de identificación (DNI/NIF o pseudónimo) y la entidad emisora.

![Pantalla principal de FirmaDoc PDF con certificado activo](assets/01_inicio_certificado_activo.png)
*Pantalla principal **FirmaDoc PDF**: el recuadro verde destaca la tarjeta **Certificados Digitales** con un certificado activo y listo para firmar.*

### 2.3. Recorrido por la pantalla principal

La pantalla de inicio reúne todas las acciones principales de forma clara:

| Icono | Elemento en pantalla | Ubicación | Para qué sirve |
| :---: | :--- | :--- | :--- |
| ![Escudo](assets/icons/security.svg) | **Privacidad y Aviso Legal** | Barra superior derecha | Abre la información de seguridad, privacidad y validez legal |
| ![Engranaje](assets/icons/settings.svg) | **Ajustes** | Barra superior derecha | Abre **Ajustes de Firma** (rúbrica, textos por defecto y tema) |
| ![Carpeta](assets/icons/folder.svg) | **Firmar documento PDF** | Botón azul superior | Abre un PDF para verlo, colocar la firma donde quieras y firmarlo |
| ![Capas](assets/icons/layers.svg) | **Firmar múltiples PDF** | Botón azul inferior | Permite seleccionar varios PDF y firmarlos en bloque de una sola vez |
| ![Verificado](assets/icons/verified.svg) | **Certificados Digitales** | Tarjeta central | Muestra tu certificado activo y botones para importar (![Importar](assets/icons/file_open.svg)) o cambiar certificado (![Llave](assets/icons/key.svg)) |
| ![Rúbrica](assets/icons/draw.svg) | **Ajustes de Firma** | Tarjeta inferior | Acceso rápido para configurar tu rúbrica y textos predeterminados |
| ![Documento](assets/icons/desc.svg) | **Documentos recientes** | Parte inferior | Lista de tus últimos PDF firmados para consultarlos, compartirlos o guardarlos |

---

## 3. Guía por funcionalidades y flujos principales

### 3.1. Firmar un documento PDF paso a paso

**Objetivo:** Abrir un documento PDF, elegir la página y el lugar exacto de la firma, personalizar su aspecto y generar el PDF firmado.

```mermaid
flowchart TD
    A["1. Pulsa 'Firmar documento PDF'"] --> B["2. Elige el archivo PDF"]
    B --> C["3. Navega hasta la página deseada"]
    C --> D["4. Toca o arrastra el recuadro de firma"]
    D --> E["5. Pulsa 'Configurar y Firmar'"]
    E --> F["6. Revisa certificado, páginas, bloqueo y rúbrica"]
    F --> G["7. Pulsa 'Firmar Documento'"]
    G --> H["8. Comparte, guarda o abre el PDF firmado"]
```

#### Paso 1: Selecciona el documento
1. En la pantalla principal, toca **Firmar documento PDF**.
2. Se abrirá el selector de archivos de tu teléfono. Busca y toca el documento `.pdf` que deseas firmar.

#### Paso 2: Explora el documento y elige la página
1. Se abrirá la pantalla **Visualizar PDF**.
2. Si el documento tiene varias páginas, usa los botones **Anterior** (`<`) y **Siguiente** (`>`) situados en la esquina superior derecha (**1**). El contador central te indica en qué página estás (por ejemplo, `1 / 3`).
3. Para leer la letra pequeña con comodidad:
   - **Pellizca con dos dedos** sobre la página para acercar o alejar la vista.
   - Haz **doble toque** sobre la página para alternar rápidamente entre tamaño normal y zoom ampliado.
   - Toca el aviso flotante superior derecho (**Restablecer**) cuando quieras volver al tamaño original.

![Visor PDF con recuadro de firma](assets/02_visor_pdf_recuadro.png)
*Visor **Visualizar PDF**: (1) selector de páginas, (2) recuadro interactivo de firma con tirador de esquina y (3) botón **Configurar y Firmar**.*

#### Paso 3: Coloca y ajusta el recuadro de firma
1. **Toca directamente** en el punto de la página donde quieres que aparezca tu sello de firma; el recuadro se centrará automáticamente ahí.
2. **Arrastra el recuadro** con un dedo para afinar su posición.
3. **Cambia su tamaño** arrastrando el tirador situado en la esquina inferior derecha del recuadro (**2**).

> [!TIP]
> **¿No ves bien la zona de firma?** Haz doble toque o pellizca con dos dedos para ampliar la página, ajusta el recuadro con precisión y luego pulsa el botón **Restablecer** para ver cómo queda en el conjunto de la página.

#### Paso 4: Configura los detalles de la firma
1. Toca el botón azul **Configurar y Firmar** (**3**) en la parte inferior de la pantalla.
2. Se abrirá el panel **Configuración de la Firma** con cuatro bloques:
   - **Certificado Digital:** Comprueba que tu certificado aparece seleccionado (verás la etiqueta **Preseleccionado por defecto**). Si quieres usar otro, pulsa **Cambiar certificado** o **Importar archivo .pfx / .p12**.
   - **Ámbito de la Firma y Bloqueo:**
     - Elige si quieres firmar **Solo página X** (la página actual) o **Todas las páginas** (estampará la firma en la misma posición en todas las páginas del documento).
     - Activa el interruptor **Bloquear documento tras firmar** (![Candado](assets/icons/lock.svg)) si deseas sellar el PDF para que nadie pueda modificarlo ni añadir anotaciones después.
   - **Aspecto Visual de la Firma:** Elige una de las cuatro opciones:
     - **Rúbrica guardada:** Usa la firma manuscrita o sello que configuraste previamente en Ajustes.
     - **Dibujar rúbrica ahora:** Abre un lienzo blanco (**Dibujar Rúbrica de Firma**) para firmar con el dedo en ese momento. Usa **Limpiar** si quieres repetir el trazo y **Aceptar** cuando esté lista.
     - **Elegir de galería:** Selecciona una imagen de tu firma escaneada o un sello corporativo desde la galería del móvil.
     - **Solo texto:** Muestra únicamente los datos del certificado y fecha sin imagen (estilo clásico).
   - **Datos de la Firma:**
     - Escribe opcionalmente el **Motivo de la firma** (ejemplo: *Conforme con el contenido*) y el **Lugar / Ubicación** (ejemplo: *Madrid, España*).
     - Marca o desmarca **Incluir fecha y hora exacta** e **Incluir emisor y DNI / Pseudónimo** según lo que necesites mostrar en el sello.

![Panel de Configuración de la Firma](assets/03_panel_configuracion_firma.png)
*Panel **Configuración de la Firma**: se resaltan el interruptor **Bloquear documento tras firmar** y el botón final **Firmar Documento**.*

![Panel Dibujar Rúbrica de Firma](assets/04_panel_dibujar_rubrica.png)
*Ventana **Dibujar Rúbrica de Firma** para trazar tu firma con el dedo y confirmarla con **Aceptar**.*

#### Paso 5: Finaliza la firma
1. Toca el botón **Firmar Documento**.
2. Aparecerá brevemente el mensaje **Firmando documento...** mientras se genera el sello visual y la firma criptográfica.
3. Al terminar, pasarás automáticamente a la pantalla **Documento Firmado**.

---

### 3.2. Revisar, guardar y compartir el documento firmado

**Objetivo:** Verificar que la firma se ve correctamente y enviar o guardar el PDF resultante.

En la pantalla **Documento Firmado** verás:
1. Un aviso verde superior: **¡Documento firmado digitalmente con éxito!**
2. La **Vista previa del PDF firmado**, donde puedes comprobar el resultado visual real de la página.
3. La tarjeta **Detalles de la Firma Digital** con el distintivo **PAdES** y el resumen completo: firmante, fecha y hora, páginas firmadas, nombre del archivo y el sello de verificación criptográfica válida. Si activaste el bloqueo, aparecerá el aviso naranja **Documento Bloqueado contra modificaciones (DocMDP)**.
4. Tres botones de acción al final de la pantalla:
   - ![Compartir](assets/icons/share.svg) **Compartir documento:** Envía el PDF firmado por correo electrónico, WhatsApp, Telegram, Google Drive o cualquier app instalada.
   - ![Descargar](assets/icons/download.svg) **Guardar en dispositivo:** Abre el gestor de carpetas de Android para guardar una copia en **Descargas** o donde tú decidas.
   - **Abrir con otra aplicación:** Abre el PDF firmado en otro visor (por ejemplo, Adobe Acrobat Reader) para comprobar la firma allí.

![Pantalla Documento Firmado](assets/05_resultado_documento_firmado.png)
*Pantalla **Documento Firmado** con la vista previa del PDF, la ficha **PAdES** de auditoría y las opciones para compartir, guardar o abrir.*

---

### 3.3. Firmar varios PDF a la vez (Firma por Lotes)

**Objetivo:** Firmar múltiples documentos PDF de una sola vez aplicando tu certificado activo y tus ajustes predeterminados.

> [!IMPORTANT]
> **Requisito previo:** Antes de iniciar una firma por lotes, asegúrate de tener un certificado **Activo / Predeterminado** en la pantalla principal. Si no hay ninguno seleccionado, la app te pedirá que elijas uno primero.

1. (Opcional) Si quieres personalizar el motivo, la ubicación, la rúbrica, el bloqueo o si se firman todas las páginas, configúralo antes en **Ajustes de Firma** (![Ajustes](assets/icons/settings.svg)).
2. En la pantalla principal, toca el botón **Firmar múltiples PDF**.
3. En el selector de archivos de Android, mantén pulsado el primer PDF para activar la selección múltiple y ve tocando el resto de documentos que quieras firmar. Pulsa **Seleccionar** o **Abrir**.
4. Verás la ventana **Firmando documentos en lote...** con una barra de progreso y el nombre de cada archivo mientras se procesa.
5. Al terminar, aparecerá la ventana **¡Firma por Lotes Finalizada!** indicando cuántos documentos se firmaron correctamente (por ejemplo: *Se han firmado correctamente 5 de 5 documentos*). Pulsa **Aceptar**.
6. Todos los documentos firmados quedarán disponibles al instante en la sección **Documentos recientes** de la pantalla principal para que puedas abrirlos, compartirlos o guardarlos.

![Diálogos de progreso y resumen en Firma por Lotes](assets/06_firma_lotes_progreso_y_resumen.png)
*Ventanas de progreso (**Firmando documentos en lote...**) y resumen final (**¡Firma por Lotes Finalizada!**).*

---

### 3.4. Guía rápida de tipos de certificado y gestos

#### Tipos de certificado reconocidos automáticamente
FirmaDoc PDF identifica el tipo de certificado digital que utilizas y adapta la información mostrada:

| Tipo de certificado | Qué identifica |
| :--- | :--- |
| **Personal / Ciudadano** | Titular y número de DNI / NIF (por ejemplo, FNMT Persona Física o DNIe). |
| **Funcionario / Empleado Público** | Nombre del empleado público, unidad organizativa, cuerpo y cargo. |
| **Pseudónimo** | Código de pseudónimo oficial para actuaciones administrativas. |

#### Gestos disponibles en el visor PDF

| Gesto | Qué hace |
| :--- | :--- |
| **Toque simple** sobre la página | Coloca el recuadro de firma centrado en ese punto |
| **Arrastrar** el recuadro de firma | Mueve el recuadro a la posición exacta que desees |
| **Arrastrar la esquina inferior derecha** del recuadro | Aumenta o reduce el tamaño del sello de firma |
| **Pellizcar con dos dedos** | Amplía (hasta 4,5x) o reduce el zoom de la página |
| **Doble toque** sobre la página | Alterna rápidamente entre vista normal y zoom ampliado (2,2x) |

---

## 4. Ajustes, personalización y privacidad

Para acceder a la configuración, toca el icono de **Engranaje** (![Ajustes](assets/icons/settings.svg)) en la barra superior derecha o toca la tarjeta **Ajustes de Firma** en la pantalla principal.

![Pantalla Ajustes de Firma](assets/07_ajustes_de_firma.png)
*Pantalla **Ajustes de Firma** con la rúbrica predeterminada en estado **Activa**, textos por defecto, interruptores de firma y acceso legal.*

### 4.1. Rúbrica Predeterminada
Configura aquí la firma manuscrita o imagen de sello que quieres reutilizar siempre sin tener que dibujarla en cada documento:
- **Dibujar rúbrica:** Abre el panel de trazo para dibujar tu firma con el dedo y guardarla.
- **Seleccionar imagen:** Elige una imagen de tu galería (por ejemplo, una foto recortada de tu firma en papel o el sello de tu empresa).
- **Eliminar rúbrica:** Borra la rúbrica guardada actualmente (solo aparece cuando tienes una rúbrica **Activa**).

### 4.2. Textos Predeterminados y Opciones por Defecto
Ahorra tiempo rellenando automáticamente los campos más habituales:
- **Motivo predeterminado:** Texto que aparecerá por defecto al firmar (por ejemplo: *Conforme con el contenido*).
- **Lugar predeterminado:** Ciudad o ubicación que aparecerá por defecto (por ejemplo: *Madrid, España*).
- **Incluir fecha y hora:** Actívalo para que el sello muestre siempre la fecha y hora exacta de la firma.
- **Incluir datos del emisor:** Muestra la autoridad que emitió tu certificado y tu DNI/NIF o pseudónimo.
- **Bloquear documento tras firmar:** Si lo activas, todos los documentos (individuales y por lotes) se sellarán contra modificaciones posteriores por defecto.
- **Firmar todas las páginas:** Si lo activas, la firma se estampará por defecto en todas las páginas de cada PDF.

### 4.3. Ajustes de pantalla
Personaliza la apariencia visual de la aplicación:
- **Cambio automático día/noche:** Desactivado por defecto para mantener siempre el diseño corporativo claro. Si lo activas, la aplicación cambiará entre modo claro y modo oscuro siguiendo el horario configurado en tu teléfono Android.
- **Modo oscuro permanente:** Cuando el cambio automático está desactivado, puedes activar este interruptor para usar la aplicación siempre con fondo oscuro.

### 4.4. Privacidad, Aviso Legal y borrado de datos
Desde la tarjeta **Política de Privacidad y Aviso Legal** (al final de Ajustes, o tocando el icono de **Escudo** ![Escudo](assets/icons/security.svg) en la pantalla de Inicio) puedes consultar en cualquier momento:
- Cómo se protegen tus certificados y claves privadas dentro del hardware seguro de Android.
- El marco normativo y validez legal de las firmas generadas (eIDAS, PAdES, Ley 6/2020).
- Las licencias de componentes incluidos.

> [!NOTE]
> **Cómo borrar tu historial o datos de la app:** Al no existir cuentas ni servidores en la nube, tú tienes el control total. Si deseas borrar el historial de **Documentos recientes**, tu rúbrica guardada o tus preferencias, ve a los **Ajustes de Android** > **Aplicaciones** > **FirmaDoc PDF** > **Almacenamiento** y pulsa **Borrar datos**.

---

## 5. Preguntas frecuentes (FAQ) y solución de problemas

### El botón "Firmar Documento" aparece desactivado o no puedo firmar por lotes
- **Causa probable:** No has seleccionado ningún certificado digital todavía.
- **Solución:** En el panel **Configuración de la Firma** (o en la tarjeta **Certificados Digitales** de la pantalla principal), pulsa **Seleccionar certificado** / **Elegir del almacén de Android** o **Importar archivo .pfx / .p12**.

### No puedo importar mi archivo `.p12` o `.pfx`
- **Causa probable:** La contraseña introducida no es correcta o el archivo está dañado/incompleto.
- **Solución:** Comprueba mayúsculas, minúsculas y símbolos de la contraseña que usaste al descargar el certificado. Si el problema continúa, vuelve a descargar o exportar el certificado desde tu entidad emisora.

### No aparece mi certificado al pulsar "Elegir del almacén de Android"
- **Causa probable:** El certificado aún no está instalado en el almacén de credenciales de usuario de Android.
- **Solución:** No hace falta que lo instales en el sistema si tienes el archivo `.p12` o `.pfx`: usa directamente el botón **Importar .pfx / .p12** dentro de FirmaDoc PDF. Si prefieres instalarlo en Android, ve a *Ajustes del teléfono > Seguridad > Cifrado y credenciales > Instalar un certificado > Certificado de usuario y aplicación*.

### Al abrir el PDF firmado en otro visor, ¿por qué dice que el documento está bloqueado?
- **Causa probable:** Tenías activada la opción **Bloquear documento tras firmar** en el panel de firma o en **Ajustes de Firma**.
- **Solución:** Esto es un comportamiento de seguridad esperado para evitar manipulaciones posteriores. Si necesitas que otra persona vuelva a firmar el mismo PDF después de ti, desactiva **Bloquear documento tras firmar** antes de generar la firma.

### La aplicación no muestra mi rúbrica aunque elegí "Rúbrica guardada"
- **Causa probable:** Aún no has dibujado ni subido una rúbrica predeterminada en Ajustes.
- **Solución:** Entra en **Ajustes de Firma** (icono de engranaje en la pantalla principal), pulsa **Dibujar rúbrica** o **Seleccionar imagen** y guárdala. Comprueba que aparece la etiqueta verde **Activa**.

### No encuentro dónde se guardó el PDF firmado en mi teléfono
- **Causa probable:** La copia interna de la aplicación aparece en **Documentos recientes**, pero aún no la has exportado a tu carpeta de **Descargas**.
- **Solución:** Toca el documento en **Documentos recientes** en la pantalla principal para abrir **Documento Firmado** y pulsa **Guardar en dispositivo** para elegir la carpeta que prefieras (por ejemplo, *Descargas* o *Documentos*).

### Error al abrir o leer un archivo PDF
- **Causa probable:** El archivo PDF está dañado, protegido con contraseña de apertura o no se descargó por completo desde el correo/navegador.
- **Solución:** Vuelve a descargar el archivo PDF y comprueba que puedes abrirlo sin contraseña antes de seleccionarlo en FirmaDoc PDF.

---

## 6. Origen de los recursos gráficos y capturas en vivo

- **Icono y banner oficiales:** Copiados directamente desde los activos de Google Play del repositorio (`docs/assets/app_icon.png` y `docs/assets/feature_banner.png`).
- **Iconos de interfaz:** Iconos vectoriales en `docs/assets/icons/` equivalentes a los iconos reales mostrados en la barra superior, botones y tarjetas de la aplicación.
- **Capturas de pantalla:** Este entorno de ejecución no dispone de virtualización KVM ni de un emulador Android conectado, por lo que las 7 capturas incluidas en `docs/assets/` son **maquetas visuales de alta fidelidad** generadas a partir del diseño real en Jetpack Compose y los textos oficiales de `strings.xml`.
- **Sustitución por capturas reales de dispositivo:** Si conectas un móvil Android o ejecutas un emulador en tu equipo local, puedes tomar capturas reales con el script `google_play_assets/screenshots/capture_device_screenshots.ps1` y reemplazar los archivos en `docs/assets/` manteniendo los mismos nombres.
