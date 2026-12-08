# RITNOVA

**Juego de ritmo y reflejos para móviles, hecho con Flutter y Flame.**
Las teclas caen por cuatro carriles y hay que tocarlas justo cuando cruzan la barra de toque, siguiendo el ritmo de la canción.

> **Estado del proyecto: versión final (Android e iOS).** Esta guía describe lo que la app hace hoy.

> **Descarga directa (siempre el último release):** [Android · Ritnova.apk](https://github.com/Yahariorenoseishun/Ritnova/releases/latest/download/Ritnova.apk) · [iOS · Ritnova.ipa, sin firmar](https://github.com/Yahariorenoseishun/Ritnova/releases/latest/download/Ritnova.ipa)

<p align="center">
  <img src="docs/capturas/portada.png" alt="RITNOVA" width="720">
</p>

<p align="center">
  <img src="docs/capturas/inicio.png" alt="Inicio" width="32%">
  <img src="docs/capturas/niveles.png" alt="Niveles" width="32%">
  <img src="docs/capturas/pre_nivel.png" alt="Pantalla previa con habilidades" width="32%">
</p>
<p align="center">
  <img src="docs/capturas/juego.png" alt="Juego" width="32%">
  <img src="docs/capturas/resultado.png" alt="Resultado" width="32%">
</p>

<p align="center"><sub>Imágenes de presentación: simulaciones de la interfaz de la app.</sub></p>

---

## Contenido

1. [Qué es](#qué-es)
2. [Por qué se hizo esta idea y no otra](#por-qué-se-hizo-esta-idea-y-no-otra)
3. [Prerrequisitos](#prerrequisitos)
4. [Cómo instalarla](#cómo-instalarla)
5. [Cómo funciona](#cómo-funciona)
6. [Stack tecnológico](#stack-tecnológico)
7. [Estructura del proyecto](#estructura-del-proyecto)
8. [Cómo desarrollar](#cómo-desarrollar)
9. [Cómo compilarla](#cómo-compilarla)

---

## Qué es

RITNOVA (de *ritmo* + *nova*) es un juego móvil de ritmo en horizontal. El jugador elige un nivel, ajusta la partida a su gusto y toca los carriles en el momento exacto en que las teclas llegan a la zona de toque. Cada toque se evalúa como **Perfect**, **Great**, **Bad** o **Miss**, y eso determina los puntos, el combo y la vida restante.

La identidad visual gira en torno al amarillo y al naranja sobre fondo oscuro (la "nova"), con la tipografía Poppins.

## Por qué se hizo esta idea y no otra

Es un proyecto académico de la materia de **Desarrollo de Aplicaciones Móviles**. Su objetivo es recorrer el proceso completo de crear una app: encontrar la idea, analizarla (diagramas UML), diseñarla (wireframes, sistema de diseño y prototipo en Figma), programarla por módulos, probarla y documentarla.

**Las dos ideas que se evaluaron** fueron:

- un **juego de ritmo** (esta app), y
- un **generador de currículums**: formularios guiados, plantillas de diseño y exportación a PDF.

**Se eligió el juego de ritmo porque:**

1. **Tiene un reto técnico real.** Sincronizar la animación, el toque del jugador y el audio en tiempo real era justo lo que se quería aprender; el generador de currículums (formularios y PDF) era más fácil pero menos exigente.
2. **Se puede construir por etapas.** Se pudo probar desde el primer módulo: primero los carriles, luego los juicios, luego la música sincronizada, y así hasta tener un juego completo.
3. **Ejercita el diseño.** Es una app muy visual, que permitió trabajar un sistema de diseño, animaciones y un prototipo en Figma.
4. **No necesita internet ni una base de datos compleja.** Solo guarda récords, favoritos y ajustes en el teléfono.
5. **Es un género que al autor le gusta**, lo que ayuda a terminar un proyecto de dos meses.

**Por qué Flutter y Flame, y no desarrollo nativo ni Unity:**

- **Flutter** permite escribir **un solo código (Dart) para Android e iOS**, en vez de aprender y mantener dos proyectos (Kotlin y Swift). Para un plazo de dos meses y un principiante, es lo más razonable.
- **Flame** es un motor de juegos hecho para Flutter: trae el ciclo de juego y el manejo de audio sin salir del mismo lenguaje. Su latencia de audio es buena para un proyecto académico; Unity o un motor nativo habrían sido más precisos, pero con una curva de aprendizaje mucho mayor.

## Prerrequisitos

### Para solo jugar

| Plataforma | Qué necesitas |
|---|---|
| **Android** | Un teléfono Android con permiso para instalar apps que no vienen de Google Play |
| **iOS** | Un iPhone o iPad, una Mac o un PC con Sideloadly o AltStore, y un Apple ID (el IPA no está firmado) |

No se necesita internet para jugar: la tipografía y el audio vienen dentro de la app.

### Para desarrollar o compilar el proyecto

| Herramienta | Para qué | Versión usada |
|---|---|---|
| **Git** (y GitHub Desktop, opcional) | Descargar el código y guardar los cambios | cualquiera reciente |
| **Flutter SDK** | Compilar y ejecutar la app | 3.47 (canal stable), con Dart 3 |
| **Android Studio** | Trae el SDK de Android y el emulador | cualquiera reciente |
| **JDK 17** | Lo necesita Android para compilar (Android Studio ya lo incluye) | 17 |
| **Visual Studio Code** con las extensiones *Flutter* y *Dart* | Editor de código | cualquiera reciente |
| Un **teléfono Android con depuración USB** o un emulador | Probar la app | — |
| **Solo para iOS:** una **Mac** con **Xcode** y **CocoaPods** | Compilar y probar en iPhone | Xcode reciente |

Para comprobar que todo quedó bien instalado, corre `flutter doctor` en una terminal: debe marcar las secciones de Flutter y Android sin errores. Compilar para iOS no es posible desde Windows: requiere una Mac con Xcode (o el servidor macOS de GitHub Actions, que se usa en este proyecto).

## Cómo instalarla

RITNOVA está hecha con Flutter, así que apunta a **Android e iOS**. Cada release de GitHub incluye un archivo para cada plataforma, con un **nombre fijo (sin número de versión)**, por lo que estos enlaces siempre descargan el último release:

| Plataforma | Archivo | Enlace permanente |
|---|---|---|
| Android | `Ritnova.apk` | <https://github.com/Yahariorenoseishun/Ritnova/releases/latest/download/Ritnova.apk> |
| iOS | `Ritnova.ipa` | <https://github.com/Yahariorenoseishun/Ritnova/releases/latest/download/Ritnova.ipa> |

Cualquiera puede armar el enlace a partir de la dirección del repositorio: `{repositorio}/releases/latest/download/Ritnova.apk`.

### Android

1. Abre el enlace del APK en tu teléfono (o descarga el archivo y pásalo al teléfono).
2. Ábrelo. Si Android te lo pide, permite instalar apps de esa fuente.
3. Abre RITNOVA y juega con el teléfono en horizontal.

### iPhone y iPad (iOS)

El IPA del release **no está firmado**, porque firmar apps de iOS exige una cuenta de pago de Apple Developer. Para instalarlo en un iPhone hay dos caminos:

1. **Con Sideloadly o AltStore** (en Windows o Mac): descarga `Ritnova.ipa`, conecta el iPhone, y la herramienta firma la app con tu Apple ID. Con una cuenta gratuita la app funciona durante 7 días y hay que volver a instalarla.
2. **Con una Mac y Xcode:** abre el proyecto, elige tu iPhone y ejecuta (ver [Cómo compilarla](#cómo-compilarla)).

> El IPA se construye automáticamente en GitHub Actions, pero **todavía no se ha probado en un dispositivo iOS real**, porque el desarrollo se hizo en Windows. El juego en Android sí está probado en un teléfono físico.

### Desde el código

```bash
git clone https://github.com/Yahariorenoseishun/Ritnova.git
cd Ritnova
flutter pub get
flutter run
```

Conecta un teléfono con depuración USB o abre un emulador antes de `flutter run`. El juego se abre en horizontal.

## Cómo funciona

Primero se explica **cómo se usa** la app (reglas, habilidades, niveles y pantallas) y después **cómo está hecha por dentro**.

### Cómo se juega

- **4 carriles** en perspectiva. Las teclas nacen arriba y caen hacia la barra naranja de la zona de toque.
- Se empieza con **150 de vida**. Si llega a 0, la partida termina.
- El patrón de teclas es **fijo por nivel**, así que cada nivel siempre se juega igual.
- Nunca se piden **más de dos dedos** a la vez.

#### Juicios, puntos y vida

| Resultado | Cuándo | Puntos | Vida | Combo |
|---|---|---|---|---|
| **Perfect** | Toque en el momento exacto (±50 ms) | +100 | +1 | sube |
| **Great** | Toque bueno, no exacto (±100 ms) | +50 | — | sube |
| **Bad** | Toque un poco lento o adelantado (±160 ms) | 0 | −3 | se pierde |
| **Miss** | No se tocó la tecla, o el toque fue muy fuera de tiempo | 0 | −6 | se pierde |
| **Hold** | Una tecla larga mantenida hasta el final | +100 | — | — |

Los puntos se multiplican por las [habilidades](#habilidades) activas, y la vida que se pierde también cambia con ellas.

#### Tipos de teclas

- **Normales:** se tocan una vez.
- **Largas:** hay que apoyar el dedo y mantenerlo hasta que terminen. Soltar antes cuenta como Bad, y soltar en el último instante cuenta como completada.
- **Anchas:** cubren varios carriles, y se tocan en cualquiera de ellos.
- **Dobles:** dos teclas al mismo tiempo, para dos dedos.
- **Colores:** el color solo indica el tipo de sonido (celeste = voz, rosa = instrumento, verde = coro).

#### Combo y efecto nova

Al llegar a combos de **10, 25, 50, 75 y 100** se dispara el efecto *nova*: un sonido y anillos de luz que salen de la zona de toque.

#### Resultado y rango

Al terminar, la pantalla de resultados muestra el puntaje, el combo máximo, los juicios y el **rango**, que se calcula por precisión (Perfect cuenta 100%, Great 60%, Bad 20% y Miss 0%):

| Rango | Precisión |
|---|---|
| S | 95% o más |
| A | 85% o más |
| B | 70% o más |
| C | 50% o más |
| D | menos de 50% |
| F | te quedaste sin vida |

Las habilidades **no** cambian el rango. Si terminas un nivel con *All Perfect* o *Full Combo*, aparece una animación especial.

### Habilidades

Funcionan como los "mods" de osu!: las **ayudas** hacen la partida más fácil pero multiplican tus puntos por menos de 1, y los **retos** la hacen más difícil y los multiplican por más de 1. Se activan en la pantalla previa de cada nivel o en **Opciones → Habilidades**, y se guardan.

| Habilidad | Tipo | Efecto | Puntos |
|---|---|---|---|
| **Concentración** | Ayuda | Los fallos quitan la mitad de vida | ×0.90 |
| **Combo experto** | Ayuda | Cada 10 de combo devuelve 5 de vida | ×0.90 |
| **Margen amplio** | Ayuda | Las ventanas de tiempo son 25% más amplias | ×0.85 |
| **Nerviosismo** | Reto | Los fallos quitan 50% más de vida | ×1.10 |
| **Precisión** | Reto | Las ventanas de tiempo son 25% más estrictas | ×1.15 |
| **Rompedor de combos** | Reto | Las teclas caen 25% más rápido | ×1.20 |

Los multiplicadores se multiplican entre sí, y las parejas contrarias (Concentración con Nerviosismo, Margen amplio con Precisión) no se activan juntas.

### Niveles

Cada nivel son **dos archivos**: un `.json` con la información y las teclas en `assets/niveles/`, y un audio `.wav` en `assets/audio/`. La app los detecta sola al abrirse, sin tocar el código.

```json
{
  "id": "mi-nivel",
  "nombre": "MI NIVEL",
  "audio": "mi_nivel.wav",
  "bpm": 120,
  "dificultad": 3,
  "notas": [
    [1.5, 0, 0],
    [2.0, 2, 1.2, 3, 2]
  ]
}
```

Cada nota es `[tiempo, carril, duración, tipo, ancho, texto]` y solo los tres primeros son obligatorios:

- **tiempo:** el segundo exacto de la canción en que debe tocarse.
- **carril:** de 0 a 3, de izquierda a derecha.
- **duración:** 0 para una tecla normal, y mayor que 0 para una larga (en segundos).
- **tipo:** 0 normal, 1 celeste, 2 rosa, 3 verde.
- **ancho:** cuántos carriles cubre (1 a 4).
- **texto:** una sílaba opcional que se muestra sobre la tecla.

**Para agregar un nivel:** copia el `.json` a `assets/niveles/` y el audio a `assets/audio/`, y haz un reinicio completo de la app (`q` y luego `flutter run`).

**Dificultad:** se estima por las teclas por segundo: menos de 1.0 es 1 estrella, menos de 1.6 son 2, menos de 2.2 son 3, menos de 3.0 son 4, y 5 estrellas el resto.

#### Editor de niveles

`herramientas/editor_niveles.html` es un editor visual que se abre con doble clic en Chrome o Edge, sin instalar nada y sin internet. Muestra la onda de la canción en tres bandas (graves, medios y agudos), detecta el BPM y los golpes, pega las teclas a la rejilla, permite teclas largas, anchas, de colores y con sílabas, y marcar secciones. Tiene vista previa del juego y exporta el nivel como `.json`.

#### Niveles incluidos

| Nivel | Dificultad | Audio |
|---|---|---|
| Nova Sprint | 3 ★ | Original, creado para el proyecto |
| Fly With Me | 4 ★ | EuGenius & VikA, CC BY 4.0 |
| let's watch the stars | 4 ★ | Alex Coldfire, CC BY-ND 4.0 |
| Choose Motivation | 3 ★ | Pendiente de confirmar licencia antes de publicar |
| Brave, Dekeboko | 3 ★ | Pendiente de confirmar licencia antes de publicar |

Los niveles con canciones de uso personal no se incluyen en el repositorio (los créditos y licencias están en [`LICENCIAS_AUDIO.md`](LICENCIAS_AUDIO.md)).

### Pantallas

| Pantalla | Qué hace |
|---|---|
| **Carga** | Logo y una barra de 10 segmentos; inicia la música del menú |
| **Inicio** | Logo y los botones Favoritos, Jugar y Ajustes |
| **Niveles y Favoritos** | Lista en dos columnas con estrellas de dificultad, mejor puntaje y corazón de favorito; los bordes se desvanecen al deslizar |
| **Pantalla previa** | Antes de cada nivel: habilidades, volumen, velocidad, sincronía, multiplicador y el botón Jugar |
| **Opciones** | Ajustes generales y acceso a Habilidades, Cómo jugar, Créditos y Borrar progreso |
| **Juego** | Carriles, teclas, juicios, vida, combo, puntos y nova; con **pausa** (Continuar, Reiniciar o Salir, con cuenta 3-2-1) |
| **Resultado** | Rango, puntos con conteo animado, estadísticas, habilidades usadas y animación de fin |
| **Cómo jugar** | Seis tarjetas dibujadas que explican las reglas |
| **Créditos** | Los créditos que exigen las licencias de las canciones |

La partida se pausa sola si se minimiza la app o si se pulsa "atrás".

### Por dentro: cómo está hecha

#### Arranque de la app

`main()` prepara Flutter, bloquea la pantalla en horizontal, activa la tipografía incluida (sin descargarla de internet), carga lo guardado (`Progreso`) y los niveles (`Catalogo`), y abre la pantalla de carga. Las pantallas se abren una encima de otra con `Navigator.push`, y se reemplazan con `pushReplacement` (por ejemplo, de Juego a Resultado, para que "atrás" no regrese a una partida terminada).

#### Los niveles y el catálogo

Al abrir la app, `Catalogo.cargar()` pide a Flutter la lista de archivos incluidos, se queda con los `.json` de `assets/niveles/`, y por cada uno crea una `Cancion` (audio, BPM y lista de `Nota`) y un `Nivel` (nombre, dificultad y a qué canción pertenece). Un nivel con errores se ignora y la consola avisa cuál y por qué, así que un archivo malo no rompe la app. Los niveles se ordenan de menos a más estrellas.

#### El motor del juego

`RitnovaGame` (en `lib/game/ritnova_game.dart`) es una clase de Flame que corre unas 60 veces por segundo. Tiene un **reloj** propio (`tiempo`, en segundos). En cada vuelta:

- crea la `Tecla` de cada nota cuando el reloj llega a su segundo **menos el tiempo que tarda en caer** (`tiempoCaida = 25 / velocidad`; con velocidad 10, tardan 2.5 s);
- cada `Tecla` calcula su progreso (`1 - (tiempoObjetivo - reloj) / tiempoCaida`: 0 arriba y 1 en la barra) y se dibuja en esa posición, creciendo con la perspectiva;
- si una tecla pasa de largo sin que la toquen, cuenta como Miss.

La **perspectiva** de los carriles sale de una función (`xBorde`) que calcula la posición horizontal de cada línea según la altura; la barra de toque está al 80% de la altura de la pantalla.

#### Sincronización con la música

El juego tiene su propio **reloj** (en segundos). Cada nota guarda el segundo exacto en que debe tocarse, y cada tecla calcula su posición con la diferencia entre ese segundo y el reloj. La canción arranca cuando el reloj llega a 0, y mientras suena el reloj se corrige con la posición real del audio si se separan más de 80 ms, para que teclas y música no se desfasen.

Cada teléfono tarda distinto en reproducir el sonido, así que **Sincronía** (de −300 a +300 ms) permite compensarlo. Resultados muestra el promedio de tus toques para ayudar a calibrarla.

#### Qué pasa al tocar

1. Se calcula en qué carril cayó el dedo.
2. Se busca la tecla de ese carril más cercana en el tiempo, de hasta 0.35 s de diferencia.
3. La diferencia de tiempo decide el juicio (Perfect, Great, Bad o Miss), con las ventanas ajustadas por las habilidades.
4. `Partida.registrar` actualiza puntos, combo y vida.
5. Si era una tecla larga, empieza a sostenerse hasta que se suelta el dedo o termina.

#### Teclas largas, anchas y dobles

La cabeza de una tecla larga se juzga como una normal; si sale Perfect o Great, la tecla pasa a estado `sosteniendo` y recuerda **qué dedo** la sostiene. Soltar antes de tiempo cuenta como Bad, y hay un margen de 0.10 s al final. Una tecla ancha se toca en cualquiera de sus carriles. Una doble son dos notas con el mismo tiempo en carriles distintos, y cada una se juzga por separado.

#### Puntos, combo y vida

`Partida` guarda el estado de una partida y aplica las reglas (tabla de [Cómo se juega](#cómo-se-juega)) en el método `registrar(juicio)`. Es un `ChangeNotifier`: cada vez que algo cambia llama a `notifyListeners()`, y las pantallas que la escuchan con un `ListenableBuilder` se redibujan solas, sin refrescar nada a mano. Los multiplicadores y factores de las [habilidades](#habilidades) salen de la clase `Habilidades`, y los consultan `Partida` (puntos y vida) y `RitnovaGame` (ventanas de tiempo y velocidad).

#### La pausa

Pausar (botón, "atrás" o minimizar la app) detiene el motor y la música a la vez y abre el menú Continuar, Reiniciar y Salir. Continuar hace una cuenta 3, 2, 1 y entonces reanuda: se descarta la posición vieja de la canción y el reloj no puede dar saltos grandes (avanza como máximo 0.1 s por vuelta), para que las teclas sigan donde se quedaron.

#### Música del menú

`MusicaMenu` es un reproductor único para toda la app que repite una canción en bucle. El juego le "pide silencio" al abrirse y se lo "libera" al cerrarse, con un contador, así que nunca suena encima del nivel. Su volumen sigue al de Opciones.

#### Lo que se guarda

La app guarda en el teléfono (con `shared_preferences`):

| Dato | Clave |
|---|---|
| Favoritos | `favoritos` (ids de nivel) |
| Mejor puntaje de cada nivel | `mejor_<id>` |
| Ajustes de audio y juego | `volumenMusica`, `volumenEfectos`, `velocidad`, `desfaseMs` |
| Habilidades activas | `hab_concentracion`, `hab_comboExperto`, `hab_margenAmplio`, `hab_nerviosismo`, `hab_precision`, `hab_rompeCombos` |

Todo se puede borrar desde **Opciones → Borrar progreso**.

## Stack tecnológico

| Tecnología | Para qué se usa |
|---|---|
| **Flutter** 3.47 (canal stable) y **Dart** | Interfaz y lógica; un solo código para Android e iOS |
| **Flame** 1.38 | Motor de juego 2D: ciclo de actualización, dibujo y toques |
| **flame_audio** y **audioplayers** | Música y efectos de sonido |
| **google_fonts** 9 | Tipografía Poppins, incluida dentro de la app (funciona sin conexión) |
| **shared_preferences** 2.5 | Guardado local de récords, favoritos, ajustes y habilidades |
| **material_ui** 1.6 | Widgets Material, que en Flutter 3.47 vienen en un paquete aparte |
| **GitHub Actions** | Compila el APK y el IPA y publica un release en cada push a `main` |

**Herramientas de trabajo:** Visual Studio Code, Android Studio (SDK y emulador), Figma (diseño y prototipo), Balsamiq (wireframes), StarUML (diagramas UML), Git y GitHub Desktop.

**Arquitectura: MVC.**

- **Modelo:** `lib/models/` (notas, canciones, niveles, partida, progreso, habilidades y configuración).
- **Vista:** `lib/screens/`, `lib/widgets/` y el dibujo de teclas y escenario en `lib/game/`.
- **Controlador:** `RitnovaGame` (`lib/game/ritnova_game.dart`), que corre en cada vuelta del ciclo de juego, lee el modelo, juzga los toques y actualiza la vista.

## Estructura del proyecto

```text
lib/
├── main.dart                     Arranque de la app, tema y orientación horizontal
├── audio/
│   └── musica_menu.dart          Música de fondo de los menús, en bucle
├── game/
│   ├── ritnova_game.dart         Motor del juego (reloj, toques, juicios, música, pausa)
│   ├── escenario.dart            Carriles y zona de toque
│   ├── tecla.dart                Tecla que cae (normal, larga, ancha)
│   └── nova_efecto.dart          Efecto de anillos de luz
├── models/
│   ├── nota.dart                 Nota: tiempo, carril, duración, tipo, ancho y texto
│   ├── cancion.dart              Canción: audio, BPM y patrón
│   ├── nivel.dart                Nivel: nombre, dificultad y canción
│   ├── catalogo.dart             Lee los .json de assets/niveles y arma los niveles
│   ├── partida.dart              Puntos, combo, vida y juicios
│   ├── progreso.dart             Lo que se guarda en el teléfono
│   ├── configuracion_audio.dart  Volúmenes, velocidad y sincronía
│   └── habilidades.dart          Ayudas y retos con sus multiplicadores
├── screens/                      Carga, Inicio, Niveles, Pantalla previa, Opciones,
│                                 Habilidades, Cómo jugar, Créditos, Juego y Resultado
├── widgets/                      Botones, barra de título, línea de borde, fila de nivel,
│                                 panel de ajustes y habilidades, animación de fin
└── theme/                        Colores y estilos de texto (el sistema de diseño en código)
assets/
├── images/                       Logo
├── audio/                        Canciones de los niveles, música del menú y efecto nova
├── niveles/                      Un .json por nivel
└── google_fonts/                 Fuente Poppins (incluida para uso sin conexión)
herramientas/
└── editor_niveles.html           Editor visual de niveles
docs/                             Documentación, capturas y evidencia de licencias
LICENCIAS_AUDIO.md                Créditos y condiciones de cada canción
```

## Cómo desarrollar

1. **Descarga el proyecto** (Opción B de arriba) y ábrelo con Visual Studio Code (*File → Open Folder*).
2. **Ejecútalo** con `flutter run`. Mientras corre, en esa misma terminal: **r** recarga los cambios de código, **R** reinicia la app y **q** la cierra. Si cambias archivos de `assets/` o `pubspec.yaml`, cierra con `q` y vuelve a ejecutar.
3. **Ubica lo que quieres cambiar** con la sección [Estructura del proyecto](#estructura-del-proyecto): lo que se ve está en `lib/screens/` y `lib/widgets/`, las reglas en `lib/models/`, el juego en `lib/game/` y los colores y letras en `lib/theme/`.
4. **Tareas comunes:**
   - *Agregar un nivel:* copia su `.json` y su audio a `assets/niveles/` y `assets/audio/` (ver [Niveles](#niveles)), o créalo con el [editor de niveles](#editor-de-niveles).
   - *Cambiar un color:* `lib/theme/app_colors.dart`.
   - *Cambiar vida, puntos o la dificultad de los juicios:* `lib/models/partida.dart` y `lib/game/ritnova_game.dart`.
   - *Cambiar las habilidades:* `lib/models/habilidades.dart`.
5. **Revisa el código** antes de guardar: `flutter analyze` busca errores y avisos.
6. **Guarda los cambios con Git:** un commit por cada cambio, con un mensaje corto que diga qué hace (por ejemplo `Pantalla previa con ajustes y habilidades`). Antes de cada commit, revisa que no aparezcan archivos que empiecen con `personal`, ni claves de firma (`.jks`, `key.properties`).
7. **Al hacer push a `main`** se construyen y publican el APK y el IPA automáticamente (ver [Cómo compilarla](#cómo-compilarla)).

## Cómo compilarla

### Automática: un release en cada push a `main`

El archivo `.github/workflows/release.yml` define un flujo de **GitHub Actions** con tres trabajos. Se ejecuta en cada *push* a la rama `main` (o a mano desde la pestaña *Actions*):

1. **Android** (servidor Ubuntu): instala Java 17 y Flutter 3.47.5, descarga los paquetes, revisa el código (`flutter analyze`), construye el APK (`flutter build apk --release`) y lo guarda como **`Ritnova.apk`**.
2. **iOS** (servidor macOS): instala Flutter, construye la app sin firma (`flutter build ios --release --no-codesign`) y la empaqueta como **`Ritnova.ipa`**. Si este trabajo falla, el release se publica igual con el APK.
3. **Release:** crea un release nuevo con la etiqueta `v1.0.N` (donde N es el número de ejecución), le adjunta `Ritnova.apk` y `Ritnova.ipa`, y lo marca como el más reciente.

Los archivos tienen **siempre el mismo nombre, sin versión**, así que este enlace descarga el último, sin importar qué release sea:

```text
https://github.com/Yahariorenoseishun/Ritnova/releases/latest/download/Ritnova.apk
https://github.com/Yahariorenoseishun/Ritnova/releases/latest/download/Ritnova.ipa
```

> El formato oficial de GitHub para enlazar un archivo del último release es `{repositorio}/releases/latest/download/{archivo}` (con `/download/`).

El avance se ve en la pestaña **Actions** del repositorio y el resultado en **Releases**. Los archivos incluyen lo que esté en `assets/` dentro del repositorio; las canciones de uso personal quedan fuera porque el `.gitignore` las excluye.

### Manual

**Android**

```bash
flutter build apk --release
```

El archivo queda en `build/app/outputs/flutter-apk/app-release.apk`. Para publicar en Google Play se usa `flutter build appbundle --release`.

**iOS** (solo en una Mac con Xcode y CocoaPods)

```bash
flutter build ios --release --no-codesign
mkdir -p Payload
cp -R build/ios/iphoneos/Runner.app Payload/Runner.app
zip -qry Ritnova.ipa Payload
```

Eso genera un IPA sin firmar. Para un IPA firmado (por ejemplo, para TestFlight o la App Store) hace falta una cuenta de Apple Developer y correr `flutter build ipa` con la firma configurada en Xcode.

**Firma.** Los APK de arriba usan la firma de depuración. Para publicar en una tienda hará falta una firma propia (un archivo de claves `.jks`), que **nunca debe subirse al repositorio**.
