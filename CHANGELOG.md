# Historial de cambios de Ritnova

Juego de ritmo hecho en Flutter. Aquí se explica qué se hizo en cada etapa del proyecto, de lo más nuevo a lo más viejo.

---

## Noviembre 2026

### 26 nov: Pantallas nuevas e íconos de la app
- Nueva pantalla **Cómo jugar** (`como_jugar_screen.dart`).
- Nueva pantalla **Créditos** (`creditos_screen.dart`).
- Pantalla de **Opciones** rehecha, con un nuevo **panel de ajustes** (`panel_ajustes.dart`).
- Nuevos **íconos de la app** para Android y iPhone, y nueva imagen `ritnova_lg.png`.
- Se quitó la vista nativa de Kotlin (`RitnovaView.kt` y `ritnova_native_screen.dart`).
- Se quitó la canción Brave (`brave.mp3` y `brave.json`).

### 25 nov: Pantalla previa al nivel
- Nueva **pantalla previa al nivel** (`pre_nivel_screen.dart`), que se muestra antes de empezar una canción.
- Nuevo widget `linea_borde.dart`.
- Ajustes visuales en la barra de título, las filas de la lista de canciones y las teclas.

### 19 nov: Canciones Brave y Choose Motivation
- Se volvieron a agregar las canciones **Brave** y **Choose Motivation**, con sus niveles.
- Se ajustaron los niveles de Fly With Me y Let's Watch the Stars.
- Ajustes en la lista de canciones y en sus filas.

### 18 nov: Cambio de canciones y licencias
- Se cambió `choose_motivation.wav` por **Fly With Me** y se agregó **Let's Watch the Stars**, con sus niveles.
- Se creó el archivo de **licencias de audio** (`docs/licencias/LICENCIAS_AUDIO.md`).
- Ajustes en la parte de Android (Kotlin y `AndroidManifest.xml`).

### 12 nov: Habilidades
- Nuevo **sistema de habilidades**: modelo (`habilidades.dart`) y pantalla (`habilidades_screen.dart`).
- Conectado con la partida, el progreso y la lista de canciones.
- Se amplió la vista nativa de Kotlin.

### 9 nov: Vista nativa de Kotlin
- Se creó una **vista nativa de Android en Kotlin** (`RitnovaView.kt`) y su pantalla en Flutter (`ritnova_native_screen.dart`).
- Cambios en `MainActivity.kt` y en la configuración de Android.

### 9 nov: Animación y música del menú
- **Música de fondo del menú** (`musica_menu.dart` y `menu.wav`).
- **Celebración al terminar el nivel** (`celebracion_fin.dart`).
- Nuevo botón relleno (`boton_lleno.dart`).
- Pantalla de resultados rehecha.

### 4 nov: Nuevos niveles
- Se agregaron las canciones **Brave** y **Choose Motivation**, con sus niveles.
- Se quitó la canción `inthepool.mp3`.
- Ajustes en la pantalla de juego y en el escenario.

### 1 nov: Tipos de tecla
- **Distintos tipos de tecla** (`tecla.dart`).
- **Catálogo de canciones** (`catalogo.dart`).
- Dos niveles nuevos: **Nova Sprint** y **Dekeboko**.
- Se quitó el modo de grabación.

---

## Octubre 2026

### 29 oct: Pruebas
- Prueba de un **modo de grabación** (`grabador.dart` y `grabacion_screen.dart`).
- Prueba con la canción `inthepool.mp3`.
- Ajustes en Opciones y en la pantalla de resultados.

### 27 oct: Sincronía de audio ajustable
- Nuevo ajuste en Opciones para **sincronizar el audio con las notas**.
- Aplicado al juego y a la partida.

### 26 oct: Fuente Poppins y pantalla de carga
- Se agregó la fuente **Poppins**.
- Nueva **pantalla de carga** (`splash_screen.dart`).
- Teclas y notas rediseñadas.

### 22 oct: Versión 2.1
- Nueva **pantalla de resultados** al terminar una canción.
- **Guardado de progreso** (`progreso.dart`).
- Lista de canciones y sus filas rediseñadas.

### 20 oct: Versión 2.0
- **Efecto nuevo en los combos** (`nova_efecto.dart` y `nova.wav`).

### 20 oct: Nuevo tema de carriles
- Cambio en el diseño de los carriles (`escenario.dart`), hecho en la rama `cambios` y unido a `main` con el pull request #1.

### 19 oct: Primera versión del repositorio
- Juego base en Flutter: escenario, teclas, notas y partida.
- Pantallas de inicio, juego, lista de canciones y opciones.
- Control de volumen y configuración de audio.
- Una canción de demostración y el sonido de las teclas.
- Configuración de Android y iPhone.
