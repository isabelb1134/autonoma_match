# Autónoma Match · Autoservicio (borrador v0.1)

Pantalla táctil de autoservicio para el módulo de Autónoma Match, más un panel para el personal.

| Archivo | Qué es |
|---|---|
| `index.html` | Pantalla táctil para estudiantes. También muestra la reserva en el celular al escanear el QR (`?r=CÓDIGO`). |
| `panel.html` | Panel del personal (computadora o celular), protegido con PIN de 6 dígitos. |
| `guia-reserva.html` | Guía para reservar en el Campus Virtual, con capturas. La abre el QR de la pantalla. |
| `guia.js` | Pasos e imágenes de esa guía (los usan la pantalla y `guia-reserva.html`). |
| `comun.js` | Configuración, contenido (espacios, elencos, preguntas), reglas y conexión con la base de datos. |
| `plantilla_integrantes.csv` | Plantilla para llenar la lista de integrantes y docentes. |
| `apps-script/Code.gs` | Servidor en Google Sheets. No se sube a GitHub: se pega en Apps Script. |

## 1. Probarlo ya (modo demostración)

Sube `index.html`, `panel.html` y `comun.js` a un repositorio de GitHub y activa GitHub Pages. Sin base de datos, todo funciona con datos de prueba que se guardan solo en ese navegador.

- Pantalla: `https://TU-USUARIO.github.io/NOMBRE-REPO/`
- Panel: `https://TU-USUARIO.github.io/NOMBRE-REPO/panel.html` (PIN de prueba: **739154**)

Para ver las reservas en el panel en modo demostración, abre la pantalla y el panel en el **mismo navegador**.

## 2. Conectar la base de datos (Google Sheets, gratis)

1. Con la cuenta institucional, crea una hoja de cálculo nueva, por ejemplo "Autónoma Match – Autoservicio".
2. En la hoja, ve a **Extensiones → Apps Script**. Borra lo que aparezca y pega todo el contenido de `apps-script/Code.gs`.
3. En **Configuración del proyecto** (el ícono del engranaje):
   - Zona horaria: **(GMT-05:00) Lima**.
   - En **Propiedades del script**, agrega:
     - `PANEL_PIN`: un PIN de 6 dígitos, que no sea 123456 ni una fecha. Solo lo sabrá el personal.
     - `CALENDAR_ID`: el ID del Google Calendar de talleres (lo explica el paso 3).
4. En el editor, elige la función `instalar` y toca **Ejecutar**. Acepta los permisos. Así se crean las pestañas de la hoja.
5. Toca **Implementar → Nueva implementación → Aplicación web**:
   - Ejecutar como: **Yo**.
   - Quién tiene acceso: **Cualquier persona**.
   - Copia la URL que termina en `/exec`.
6. En `comun.js`, pega esa URL en `API_URL` y el enlace de la hoja en `HOJA_URL`. Vuelve a subir `comun.js` a GitHub.

Cada vez que cambies `Code.gs`, ve a **Implementar → Administrar implementaciones → Editar → Versión: nueva**. Así la URL se mantiene.

### Qué guarda cada pestaña

| Pestaña | Contenido |
|---|---|
| Personas | Documento y nombre de cada persona que usó la pantalla. |
| Visitas | Cada vez que alguien se acerca: hora de inicio y fin, documento, nombre, qué consultó y cómo terminó (Terminó, Inactividad o "sin terminar" si dejó la identificación a medias). Se registra aunque la persona se vaya sin tocar "Terminar". Si se cae el internet, la pantalla guarda el registro y lo envía solo cuando vuelve la conexión. |
| Reservas | Código, espacio, fecha, hora, titular, acompañantes, estado y asistencia. |
| Inscripciones | Talleres y experiencias en los que se inscribió cada persona. |
| Turnos | Cola de "Hablar con una persona". |
| Intereses | Quién quiere que le avisen de las audiciones de cada elenco. |
| Sugerencias | Sugerencias, reclamos y felicitaciones. |
| Ensayos | Asistencia a ensayos de los elencos: elenco, fecha, rol (integrante o docente), documento, nombre y firma (imagen). El panel la descarga en Word. |
| Integrantes | **Lista de integrantes y docentes de cada elenco y equipo deportivo.** Solo quienes están aquí ven la opción de firmar asistencia a ensayos, y el servidor rechaza a cualquiera que no esté. Columnas: `tipo_doc` (DNI, CE o PAS), `doc`, `nombre`, `elenco_id` (elencos: `marinera`, `folklore`, `moderna`; equipos: `voley-masculino`, `voley-femenino`, `futbol-masculino`, `futbol-femenino`), `rol` (Integrante o Docente) y `activo` (SI o NO). Si alguien está en dos elencos, va en dos filas. Para quitarle el acceso sin borrarlo, pon `activo` = NO. Puedes importar `plantilla_integrantes.csv`. |
| Espacios / Elencos | **Opcional.** Si las llenas, reemplazan el contenido de `comun.js`. En las columnas `incluye` y `reglas`, separa cada punto con punto y coma (`;`). |

## 3. Talleres desde Google Calendar

1. En Google Calendar, crea un calendario, por ejemplo "Talleres Match". Compártelo con la cuenta dueña del script, o créalo con esa misma cuenta.
2. Copia su ID desde **Configuración del calendario → Integrar el calendario**.
3. Crea cada sesión como un evento. Para los talleres de varias sesiones, usa un evento que se repite.
4. Para las experiencias, empieza el título con "Experiencia:" o escribe `Tipo: Experiencia` en la descripción.
5. En la descripción puedes poner, una por línea:

```
Sala: Sala de ensayo
Profesor: Nombre Apellido
Tipo: Taller
Aquí va la descripción que verán los estudiantes.
```

### Seguridad de la lista de integrantes

Los DNI reales van **solo** en la pestaña "Integrantes" de la hoja, nunca en `comun.js`, porque lo que se sube a GitHub Pages es público. En `comun.js` hay una lista de ejemplo (`DEMO_INTEGRANTES`) que solo se usa en el modo demostración:

| Documento | Para probar |
|---|---|
| DNI 72451836 | Integrante de Marinera |
| DNI 45678912 | Integrante de Folklore y de Danza Moderna |
| DNI 09876543 | Docente de Marinera |
| C.E. 001234567 | Integrante de Danza Moderna |
| DNI 61616161 | Integrante de Vóley Femenino |
| DNI 62626262 | Integrante de Fútbol Masculino |
| DNI 52525252 | Docente de Fútbol Masculino y Femenino |

## 4. Instalar en la pantalla táctil

- Abre Chrome en **modo quiosco**, para que no se vea la barra del navegador ni se pueda salir: `chrome.exe --kiosk --noerrdialogs --disable-pinch --overscroll-history-navigation=0 https://TU-USUARIO.github.io/NOMBRE-REPO/`
- Desactiva la suspensión y el protector de pantalla del equipo.
- Si la pantalla está en vertical, el diseño se adapta solo.

## 5. Reglas usadas

Vienen de la *Política de uso de instalaciones – Autónoma Match* (v01, 01-04-2024):

- Horario: lunes a viernes de 9:00 a 21:00 y sábados de 9:00 a 18:00.
- Turnos de 60 minutos con 15 minutos de tolerancia.
- Mínimo 3 días de anticipación y máximo 2 reservas por semana por titular.
- Deportes colectivos: máximo 10 personas. Gimnasio y PC: individual. PlayStation: máximo 2 personas por consola.

**Supuestos por confirmar:**
- Capacidad por turno: gimnasio 15, PC 10, PlayStation 4 consolas.
- La sala cultural de ejemplo.
- Los horarios de ensayo de los elencos.
- El texto de "Cómo llegar" (ingreso por la Panamericana Sur).

Se cambian en `comun.js` y en `ESPACIOS_BASE` de `Code.gs`, o desde la pestaña "Espacios".

## 6. Límites de este borrador

- **Doble sistema de reservas:** hoy las reservas oficiales se hacen en el Campus Virtual. Si se usan ambos sistemas a la vez, el mismo espacio podría quedar reservado dos veces. Antes de usarlo en serio, conviene que TI confirme si el Campus puede compartir su disponibilidad, o definir que un solo sistema mande.
- **Identificación solo con documento:** cualquiera que escriba un DNI ajeno ve las reservas de esa persona y puede cancelarlas. Cuando TI dé acceso a la lista de matriculados, se puede validar con el código de estudiante o el carné.
- **Validación de matrícula:** por ahora se acepta cualquier documento con el formato correcto.
- **Tiempo real:** el panel se actualiza cada 10 segundos. Google Sheets no envía cambios al instante.
- **Seguridad del PIN:** con Google Sheets, el PIN se valida en el servidor y nunca está en el código. Tras 5 intentos fallidos, el acceso se bloquea 5 minutos. Además, el panel se bloquea solo tras 15 minutos sin uso.
