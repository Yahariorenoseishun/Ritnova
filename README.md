# RITNOVA

**Juego de ritmo y reflejos para móviles, hecho con Flutter y Flame.**
Las teclas caen por cuatro carriles y hay que tocarlas justo cuando cruzan la barra de toque, siguiendo el ritmo de la canción.

> **Estado del proyecto: versión final para Android.** Esta guía describe lo que la app hace hoy. Lo que todavía falta para publicarla está en [Estado y hoja de ruta](#estado-y-hoja-de-ruta).

<!-- CAPTURAS: guarda las imágenes en docs/capturas y quita los comentarios de las líneas de abajo
![Inicio](docs/capturas/inicio.png)
![Niveles](docs/capturas/niveles.png)
![Pantalla previa](docs/capturas/pre_nivel.png)
![Juego](docs/capturas/juego.png)
![Resultado](docs/capturas/resultado.png)
-->

---

## Contenido

1. [Qué es](#qué-es)
2. [Por qué existe](#por-qué-existe)
3. [Cómo se juega](#cómo-se-juega)
4. [Habilidades](#habilidades)
5. [Niveles](#niveles)
6. [Pantallas](#pantallas)
7. [Cómo funciona por dentro](#cómo-funciona-por-dentro)
8. [Tecnologías utilizadas](#tecnologías-utilizadas)
9. [Estructura del proyecto](#estructura-del-proyecto)
10. [Diagramas](#diagramas)
11. [Prerrequisitos](#prerrequisitos)
12. [Cómo instalar](#cómo-instalar)
13. [Cómo desarrollar](#cómo-desarrollar)
14. [Construcción de APK y releases](#construcción-de-apk-y-releases)
15. [Protección de datos](#protección-de-datos)
16. [Audio y licencias](#audio-y-licencias)
17. [Estado y hoja de ruta](#estado-y-hoja-de-ruta)
18. [Licencia](#licencia)

---

## Qué es

RITNOVA (de *ritmo* + *nova*) es un juego móvil de ritmo en horizontal. El jugador elige un nivel, ajusta la partida a su gusto y toca los carriles en el momento exacto en que las teclas llegan a la zona de toque. Cada toque se evalúa como **Perfect**, **Great**, **Bad** o **Miss**, y eso determina los puntos, el combo y la vida restante.

La identidad visual gira en torno al amarillo y al naranja sobre fondo oscuro (la "nova"), con la tipografía Poppins.

## Por qué existe

Es un proyecto académico de la materia de **Desarrollo de Aplicaciones Móviles**. Su objetivo es recorrer el proceso completo de crear una app: encontrar la idea, analizarla (diagramas UML), diseñarla (wireframes, sistema de diseño y prototipo en Figma), programarla por módulos, probarla y documentarla.

Se eligió un juego de ritmo porque combina un reto técnico real (sincronizar animación, toque y audio en tiempo real) con algo que al autor le gusta, y porque se puede construir por etapas.

## Cómo se juega

- **4 carriles** en perspectiva. Las teclas nacen arriba y caen hacia la barra naranja de la zona de toque.
- Se empieza con **150 de vida**. Si llega a 0, la partida termina.
- El patrón de teclas es **fijo por nivel**, así que cada nivel siempre se juega igual.
- Nunca se piden **más de dos dedos** a la vez.

### Juicios, puntos y vida

| Resultado | Cuándo | Puntos | Vida | Combo |
|---|---|---|---|---|
| **Perfect** | Toque en el momento exacto (±50 ms) | +100 | +1 | sube |
| **Great** | Toque bueno, no exacto (±100 ms) | +50 | — | sube |
| **Bad** | Toque un poco lento o adelantado (±160 ms) | 0 | −3 | se pierde |
| **Miss** | No se tocó la tecla, o el toque fue muy fuera de tiempo | 0 | −6 | se pierde |
| **Hold** | Una tecla larga mantenida hasta el final | +100 | — | — |

Los puntos se multiplican por las [habilidades](#habilidades) activas, y la vida que se pierde también cambia con ellas.

### Tipos de teclas

- **Normales:** se tocan una vez.
- **Largas:** hay que apoyar el dedo y mantenerlo hasta que terminen. Soltar antes cuenta como Bad, y soltar en el último instante cuenta como completada.
- **Anchas:** cubren varios carriles, y se tocan en cualquiera de ellos.
- **Dobles:** dos teclas al mismo tiempo, para dos dedos.
- **Colores:** el color solo indica el tipo de sonido (celeste = voz, rosa = instrumento, verde = coro).

### Combo y efecto nova

Al llegar a combos de **10, 25, 50, 75 y 100** se dispara el efecto *nova*: un sonido y anillos de luz que salen de la zona de toque.

### Resultado y rango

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

## Habilidades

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

## Niveles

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

### Editor de niveles

`herramientas/editor_niveles.html` es un editor visual que se abre con doble clic en Chrome o Edge, sin instalar nada y sin internet. Muestra la onda de la canción en tres bandas (graves, medios y agudos), detecta el BPM y los golpes, pega las teclas a la rejilla, permite teclas largas, anchas, de colores y con sílabas, y marcar secciones. Tiene vista previa del juego y exporta el nivel como `.json`.

### Niveles incluidos

| Nivel | Dificultad | Audio |
|---|---|---|
| Nova Sprint | 3 ★ | Original, creado para el proyecto |
| Fly With Me | 4 ★ | EuGenius & VikA, CC BY 4.0 |
| let's watch the stars | 4 ★ | Alex Coldfire, CC BY-ND 4.0 |
| Choose Motivation | 3 ★ | Pendiente de confirmar licencia antes de publicar |
| Brave, Dekeboko | 3 ★ | Pendiente de confirmar licencia antes de publicar |

Los niveles con canciones de uso personal no se incluyen en el repositorio (ver [Audio y licencias](#audio-y-licencias)).

## Pantallas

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

## Cómo funciona por dentro

### Sincronización con la música

El juego tiene su propio **reloj** (en segundos). Cada nota guarda el segundo exacto en que debe tocarse, y cada tecla calcula su posición con la diferencia entre ese segundo y el reloj. La canción arranca cuando el reloj llega a 0, y mientras suena el reloj se corrige con la posición real del audio si se separan más de 80 ms, para que teclas y música no se desfasen.

Cada teléfono tarda distinto en reproducir el sonido, así que **Sincronía** (de −300 a +300 ms) permite compensarlo. Resultados muestra el promedio de tus toques para ayudar a calibrarla.

### Qué pasa al tocar

1. Se calcula en qué carril cayó el dedo.
2. Se busca la tecla de ese carril más cercana en el tiempo, de hasta 0.35 s de diferencia.
3. La diferencia de tiempo decide el juicio (Perfect, Great, Bad o Miss), con las ventanas ajustadas por las habilidades.
4. `Partida.registrar` actualiza puntos, combo y vida.
5. Si era una tecla larga, empieza a sostenerse hasta que se suelta el dedo o termina.

### Lo que se guarda

La app guarda en el teléfono (con `shared_preferences`):

| Dato | Clave |
|---|---|
| Favoritos | `favoritos` (ids de nivel) |
| Mejor puntaje de cada nivel | `mejor_<id>` |
| Ajustes de audio y juego | `volumenMusica`, `volumenEfectos`, `velocidad`, `desfaseMs` |
| Habilidades activas | `hab_concentracion`, `hab_comboExperto`, `hab_margenAmplio`, `hab_nerviosismo`, `hab_precision`, `hab_rompeCombos` |

Todo se puede borrar desde **Opciones → Borrar progreso**.

## Tecnologías utilizadas

| Tecnología | Para qué se usa |
|---|---|
| **Flutter** 3.47 (canal stable) y **Dart** | Interfaz y lógica; un solo código para Android e iOS |
| **Flame** 1.38 | Motor de juego 2D: ciclo de actualización, dibujo y toques |
| **flame_audio** y **audioplayers** | Música y efectos de sonido |
| **google_fonts** 9 | Tipografía Poppins, incluida dentro de la app (funciona sin conexión) |
| **shared_preferences** 2.5 | Guardado local de récords, favoritos, ajustes y habilidades |
| **material_ui** 1.6 | Widgets Material, que en Flutter 3.47 vienen en un paquete aparte |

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

## Diagramas

Los diagramas muestran el estado actual del código. Se dibujan con Mermaid, que GitHub renderiza directamente.

### Flujo de pantallas

```mermaid
flowchart LR
    A["Carga"] --> B["Inicio"]
    B --> C["Niveles"]
    B --> D["Favoritos"]
    B --> E["Opciones"]
    C --> F["Pantalla previa"]
    D --> F
    F --> G["Juego"]
    G <--> P["Pausa"]
    G --> H["Resultado"]
    H --> F
    E --> I["Habilidades"]
    E --> J["Cómo jugar"]
    E --> K["Créditos"]
```

### Clases

```mermaid
classDiagram
    class RitnovaGame {
        +double tiempo
        +double tiempoCaida
        +update(dt)
        +onTapDown(evento)
        +pausar()
        +reanudar()
    }
    class Tecla {
        +double tiempoObjetivo
        +double progreso
        +bool esLarga
        +bool resuelta
    }
    class Partida {
        +int puntaje
        +int combo
        +int vida
        +double multiplicador
        +registrar(juicio)
    }
    class Juicio {
        <<enumeration>>
        perfect
        great
        bad
        miss
        hold
    }
    class Nota {
        +double tiempo
        +int carril
        +double duracion
        +int tipo
        +int ancho
        +String texto
    }
    class Cancion {
        +String id
        +String archivo
        +double bpm
        +List~Nota~ patron
    }
    class Nivel {
        +String id
        +String nombre
        +int dificultad
        +String cancionId
    }
    class Catalogo {
        +cargar()
    }
    class Progreso {
        +cargar()
        +esFavorito(id)
        +alternarFavorito(id)
        +mejorPuntaje(id)
        +guardarAjustes()
        +guardarHabilidades()
        +borrarTodo()
    }
    class ConfiguracionAudio {
        +double volumenMusica
        +double volumenEfectos
        +double velocidad
        +double desfaseMs
    }
    class Habilidades {
        +double multiplicador
        +double factorDano
        +double factorVentana
        +double factorVelocidad
    }
    class MusicaMenu {
        +iniciar()
        +pedirSilencio()
        +liberarSilencio()
        +actualizarVolumen()
    }
    RitnovaGame "1" --> "1" Partida : lleva la cuenta
    RitnovaGame "1" *-- "*" Tecla : crea y mueve
    RitnovaGame ..> Cancion : lee el patron
    RitnovaGame ..> ConfiguracionAudio : lee velocidad y volumen
    RitnovaGame ..> Habilidades : lee los factores
    Partida ..> Juicio : recibe
    Partida ..> Habilidades : aplica el multiplicador
    Cancion "1" o-- "*" Nota : contiene
    Nivel "*" --> "1" Cancion : usa por cancionId
    Catalogo ..> Nivel : crea
    Catalogo ..> Cancion : crea
    Progreso ..> ConfiguracionAudio : guarda
    Progreso ..> Habilidades : guarda
```

### Secuencia: el jugador toca un carril

```mermaid
sequenceDiagram
    actor Jugador
    participant Pantalla as JuegoScreen
    participant Motor as RitnovaGame
    participant Tecla
    participant Partida
    Jugador->>Motor: toca un carril
    Motor->>Motor: calcula el carril y busca la tecla mas cercana
    Motor->>Motor: juzga segun la diferencia de tiempo y las habilidades
    Motor->>Partida: registrar(juicio)
    alt Perfect o Great
        Partida->>Partida: suma puntos con multiplicador y sube el combo
        opt tecla larga
            Motor->>Tecla: pasa a sosteniendo
        end
    else Bad o Miss
        Partida->>Partida: resta vida segun las habilidades y reinicia el combo
    end
    Partida-->>Pantalla: avisa que hubo un cambio
    Pantalla-->>Jugador: muestra puntos, combo, vida y juicio
```

## Prerrequisitos

**Para solo jugar**

- Un teléfono **Android** con permiso para instalar apps que no vienen de Google Play.
- No se necesita internet para jugar: la tipografía y el audio vienen dentro de la app.

**Para desarrollar o compilar el proyecto**

| Herramienta | Para qué | Versión usada |
|---|---|---|
| **Git** (y GitHub Desktop, opcional) | Descargar el código y guardar los cambios | cualquiera reciente |
| **Flutter SDK** | Compilar y ejecutar la app | 3.47 (canal stable), con Dart 3 |
| **Android Studio** | Trae el SDK de Android y el emulador | cualquiera reciente |
| **JDK 17** | Lo necesita Android para compilar (Android Studio ya lo incluye) | 17 |
| **Visual Studio Code** con las extensiones *Flutter* y *Dart* | Editor de código | cualquiera reciente |
| Un **teléfono Android con depuración USB** o un emulador | Probar la app | — |

Para comprobar que todo quedó bien instalado, corre `flutter doctor` en una terminal: debe marcar las secciones de Flutter y Android sin errores. Compilar para iOS no es posible desde Windows: requiere una Mac con Xcode.

## Cómo instalar

### Opción A: solo quiero jugar (recomendada)

1. Entra a la sección de releases: <https://github.com/Yahariorenoseishun/Ritnova/releases/latest>
2. En **Assets**, descarga el archivo `ritnova-v….apk`.
3. Ábrelo en tu teléfono Android. Si te lo pide, permite instalar apps desde esa fuente.
4. Abre RITNOVA y juega con el teléfono en horizontal.

### Opción B: desde el código

```bash
git clone https://github.com/Yahariorenoseishun/Ritnova.git
cd Ritnova
flutter pub get
flutter run
```

Conecta un teléfono con depuración USB o abre un emulador antes de `flutter run`. El juego se abre en horizontal.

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
7. **Al hacer push a `main`** se construye y publica el APK automáticamente (ver la siguiente sección).

## Construcción de APK y releases

### Automática: un release en cada push a `main`

El archivo `.github/workflows/release.yml` define un flujo de **GitHub Actions**. Cada vez que se hace *push* a la rama `main` (o se ejecuta a mano desde la pestaña *Actions*), GitHub:

1. descarga el código,
2. instala Java 17 y Flutter 3.47.5,
3. descarga los paquetes (`flutter pub get`),
4. revisa el código (`flutter analyze`),
5. construye el APK (`flutter build apk --release`),
6. crea un **release** nuevo con la etiqueta `v1.0.N` (donde N es el número de ejecución) y le adjunta el APK `ritnova-v1.0.N.apk`, con las notas de cambios y los créditos de la música.

El avance se ve en la pestaña **Actions** del repositorio y el resultado en **Releases**. El APK incluye lo que esté en `assets/` dentro del repositorio; las canciones de uso personal quedan fuera porque el `.gitignore` las excluye.

### Manual

- **APK de Android:** `flutter build apk --release` genera `build/app/outputs/flutter-apk/app-release.apk`.
- **Paquete para Google Play:** `flutter build appbundle --release`.
- **Firma:** estos APK usan la firma de depuración. Para publicar en una tienda hará falta una firma propia (un archivo de claves `.jks`), que **nunca debe subirse al repositorio**.
- **IPA de iOS:** no aplica por ahora. Compilar para iOS exige una Mac con Xcode y una cuenta de Apple Developer para firmar la app; el desarrollo actual es en Windows.

## Protección de datos

RITNOVA guarda lo mínimo y nada fuera del dispositivo.

| Dato | Dónde se guarda |
|---|---|
| Mejor puntaje, favoritos, ajustes y habilidades | Almacenamiento local de la app (`shared_preferences`), en el espacio privado de la app dentro del teléfono |
| Puntos, combo y vida de la partida | Solo en memoria mientras se juega; se borran al salir |
| Datos personales (nombre, correo, ubicación, contactos) | No se piden ni se guardan |

- La app **no tiene cuentas, ni anuncios, ni servidores propios**, y no necesita internet: la tipografía y el audio vienen dentro de la app.
- El jugador puede borrar todo lo guardado desde **Opciones → Borrar progreso**, y desinstalar la app también lo elimina.
- Si el repositorio es público, **no se suben** claves de firma, `key.properties`, `local.properties`, tokens ni contraseñas. El `.gitignore` de Flutter ya excluye los archivos generados y de configuración local, pero conviene revisar siempre la lista de cambios antes de cada commit.
- Si más adelante se agregaran puntuaciones en línea o cuentas, tendrían que añadirse un aviso de privacidad y autenticación antes de publicar.

## Audio y licencias

- La música del menú, el efecto nova y la canción *Nova Sprint* son **originales**, creados para este proyecto.
- Las canciones con licencia Creative Commons exigen crédito. Los créditos aparecen en **Opciones → Créditos** y su texto exacto está en [`LICENCIAS_AUDIO.md`](LICENCIAS_AUDIO.md). Las capturas de cada licencia se guardan en `docs/licencias/`.
- *let's watch the stars* es CC BY-ND: el audio se usa **sin modificarlo** (solo se cambió el formato de archivo).
- Las canciones de uso personal (con derechos de terceros) se identifican porque su nombre de archivo empieza con `personal`. El `.gitignore` las excluye de `assets/audio/` y `assets/niveles/`, y **no se publican ni se suben al repositorio**.
- Antes de publicar cualquier otra canción hay que confirmar su licencia y agregar su crédito.

## Estado y hoja de ruta

**Hecho**

- [x] Análisis y diseño: diagramas UML, wireframes, sistema de diseño y prototipo en Figma
- [x] Proyecto Flutter con colores y estilos de texto en código
- [x] Pantallas de Carga, Inicio, Niveles, Favoritos, Pantalla previa, Opciones, Habilidades, Cómo jugar y Créditos
- [x] Motor de juego: carriles en perspectiva, teclas normales, largas, anchas y dobles, juicios, vida, combo y puntos
- [x] Música sincronizada por reloj, con ajuste de sincronía y promedio de toques
- [x] Niveles como archivos (`.json` y audio) y editor visual de niveles
- [x] Efecto nova en combos 10, 25, 50, 75 y 100
- [x] Pausa real, con cuenta 3-2-1 y pausa automática al minimizar
- [x] Pantalla de resultados con rango y animaciones de fin
- [x] Guardado de favoritos, récords, ajustes y habilidades
- [x] Fuente Poppins incluida (sin conexión) y música del menú
- [x] Habilidades (ayudas y retos) con multiplicador de puntos
- [x] Créditos de las canciones con licencia
- [x] Release automático del APK en cada push a `main` (GitHub Actions)

**Pendiente**

- [ ] Preparar la publicación en Android: nombre de paquete propio (hoy `com.example.ritnova`), ícono, firma propia, política de privacidad y ficha de la tienda
- [ ] Confirmar la licencia de las canciones que aún no la tienen documentada
- [ ] Pruebas documentadas (tabla de pruebas) y prueba completa en teléfono
- [ ] Manual de usuario y manual técnico
- [ ] Ideas opcionales: calibración guiada de la sincronía, vibración, mantener la pantalla encendida, otros tipos de nota (flicks y slides), niveles descargables y pruebas unitarias

## Licencia

Proyecto académico. Licencia del código por definir. El audio de terceros se rige por las licencias indicadas en [`LICENCIAS_AUDIO.md`](LICENCIAS_AUDIO.md).
