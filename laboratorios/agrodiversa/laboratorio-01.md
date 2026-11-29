# AgroDiversa · Laboratorio 01 — Creación y configuración de un proyecto Flutter

En los [laboratorios de Dart](../../README.md) aprendiste a escribir programas de consola, organizar clases y funciones, transformar JSON y comprobar comportamientos mediante pruebas. Ahora utilizarás Dart para construir una aplicación móvil con Flutter.

AgroDiversa permitirá explorar observaciones agrícolas de los municipios de Colombia. En este primer laboratorio prepararás el entorno Android, crearás un proyecto desde cero, comprenderás su estructura y reemplazarás la pantalla inicial por una base propia que podrás ampliar en los laboratorios siguientes.

Todavía no consultarás datos agrícolas ni implementarás los filtros, la navegación o el acceso a internet. No necesitas descargar el código de la aplicación final para realizar esta práctica.

## Ruta del laboratorio

| Práctica | Aprendizaje principal | Duración |
|---|---|---:|
| 1.1 | Verificar Flutter, Dart, Android SDK y un dispositivo | 40 min |
| 1.2 | Crear el proyecto y ejecutar la primera aplicación | 35 min |
| 1.3 | Comprender la estructura del proyecto y pubspec.yaml | 45 min |
| 1.4 | Construir la pantalla inicial y experimentar con Hot Reload | 45 min |
| 1.5 | Analizar, probar y versionar el proyecto | 40 min |
| 1.6 | Reto integrador: base ejecutable de AgroDiversa | 65 min |
| **Total** | | **270 min (4,5 h)** |

Al finalizar podrás:

- Diferenciar Dart, Flutter, Android SDK y un dispositivo de ejecución.
- Interpretar los resultados de `flutter doctor` y solucionar problemas habituales del entorno.
- Crear un proyecto Flutter para Android mediante la terminal.
- Reconocer el punto de entrada, las dependencias y las carpetas generadas.
- Construir una pantalla mínima con widgets y comprender cómo se organizan.
- Distinguir Hot Reload, Hot Restart y una nueva ejecución.
- Configurar el nombre visible de la aplicación sin confundirlo con el nombre del paquete.
- Escribir una prueba de widgets básica y conservar el avance mediante Git.

## Preparación

Se recomienda haber completado los cinco laboratorios de Dart anteriores. Debes contar con Git, un editor (por ejemplo Visual Studio Code con las extensiones Flutter y Dart), Flutter estable y las herramientas de Android. La aplicación de referencia declara Dart `>=3.10.0 <4.0.0`; utiliza una versión estable de Flutter que incluya un Dart compatible. No instales un SDK de Dart independiente si ya utilizas el que proporciona Flutter.

Consulta la documentación oficial de [instalación de Flutter](https://docs.flutter.dev/install) y [configuración para Android](https://docs.flutter.dev/platform-integration/android/setup), seleccionando tu sistema operativo. Si tu equipo ya está configurado, verifica el entorno y continúa; no reinstales herramientas que funcionan.

Conserva los ejercicios previos. Desde este laboratorio trabajarás sobre un único proyecto móvil acumulativo, dentro de tu repositorio individual:

~~~text
agrodiversa-learning/
├── README.md
├── lab-01/
├── lab-02/
├── lab-03/
├── lab-04/
├── lab-05/
└── agrodiversa/
    └── app/
~~~

La carpeta `agrodiversa/app/` todavía no existe: la crearás en la práctica 1.2. Los siguientes laboratorios móviles modificarán esa misma aplicación; los commits permitirán recuperar sus distintas etapas. No crees un repositorio Git anidado dentro de `app/`.

Los identificadores, nombres de archivos y mensajes de los ejemplos están en inglés. La interfaz se adaptará al español de Colombia en el siguiente laboratorio.

---

## Práctica 1.1 — Preparar y verificar el entorno (40 min)

### 1. Diferenciar las herramientas

| Herramienta | Responsabilidad |
|---|---|
| Dart SDK | Lenguaje, compilador y herramientas de Dart |
| Flutter SDK | Framework, widgets y herramientas de construcción de aplicaciones |
| Android SDK | Herramientas de compilación, depuración y ejecución para Android |
| JDK | Entorno Java utilizado por las herramientas de construcción Android |
| Emulador o teléfono | Dispositivo donde puedes observar la aplicación funcionando |
| Editor | Edición, navegación y depuración del código |

Flutter incluye Dart, pero no sustituye las herramientas necesarias para construir una aplicación Android. Instalar la extensión Flutter en el editor tampoco instala por sí solo todo el entorno.

### 2. Comprobar las versiones

Abre una terminal y ejecuta:

~~~bash
git --version
flutter --version
dart --version
flutter doctor -v
~~~

Identifica la versión de Flutter, la versión de Dart que Flutter informa y la versión del Dart encontrado por la terminal. Si no coinciden, revisa el PATH para evitar utilizar otro SDK accidentalmente.

`flutter doctor -v` identifica componentes instalados, advertencias y problemas de configuración. Para este laboratorio importan especialmente Flutter, Android toolchain y un dispositivo Android utilizable. No es necesario configurar Xcode, Chrome o las herramientas de escritorio para trabajar exclusivamente con Android.

### 3. Preparar Android

Si faltan componentes del SDK, abre Android Studio y utiliza SDK Manager para instalar los componentes indicados en la guía oficial de Android para Flutter. Usa el JDK compatible con las herramientas de construcción del proyecto; no cambies versiones de Gradle o Java al azar para solucionar errores.

Si el diagnóstico señala licencias pendientes, ejecuta:

~~~bash
flutter doctor --android-licenses
~~~

Lee las licencias y acepta las que correspondan. Después vuelve a ejecutar `flutter doctor -v`.

### 4. Elegir un dispositivo

**Opción A — Emulador:** en Android Studio abre Device Manager, crea un dispositivo virtual compatible con tu equipo, descarga su imagen de sistema si es necesario e inícialo.

**Opción B — Teléfono Android:** habilita las opciones para desarrolladores y la depuración USB. Conecta el dispositivo mediante un cable de datos, desbloquéalo y autoriza la conexión de depuración con tu computador. En algunos sistemas pueden ser necesarios controladores USB.

Ejecuta:

~~~bash
flutter emulators
flutter devices
~~~

Debes identificar al menos un dispositivo con plataforma Android. `flutter emulators` muestra emuladores disponibles; `flutter devices` muestra dispositivos que Flutter puede utilizar en ese momento.

Si el emulador consume demasiados recursos, puedes utilizar un teléfono físico autorizado. No necesitas configurar las dos alternativas.

### Depuración — Interpretar un diagnóstico

| Situación | Qué comprobar |
|---|---|
| No se reconoce flutter | Instalación del SDK y ruta de su carpeta bin en PATH |
| Licencias pendientes | Ejecutar el comando de licencias y repetir doctor |
| Android toolchain incompleto | SDK Manager y componentes indicados por el diagnóstico |
| Dispositivo no encontrado | Emulador iniciado o USB, autorización y cable de datos |
| Error relacionado con Java o Gradle | Versión del JDK que informa doctor y compatibilidad de las herramientas |

No cambies varias configuraciones al mismo tiempo: registra el mensaje, modifica una causa probable y vuelve a comprobar.

### Comprobación

Explica por qué un programa Dart de consola puede funcionar aunque todavía no puedas ejecutar una aplicación Android.

---

## Práctica 1.2 — Crear y ejecutar el proyecto (35 min)

### 1. Crear el espacio de trabajo

Abre la raíz de tu repositorio individual. Si todavía no tienes uno, créalo como se indica en la práctica 1.5 y trabaja dentro de él desde el principio. Crea la carpeta de la aplicación móvil:

~~~bash
mkdir agrodiversa
cd agrodiversa
flutter create --platforms=android --project-name agrodiversa --empty app
cd app
~~~

Si la carpeta `agrodiversa` ya existe y no contiene un proyecto móvil, entra en ella en lugar de crearla de nuevo. No ejecutes `flutter create` sobre una aplicación existente sin revisar su contenido.

- `flutter create` genera un proyecto Flutter.
- `--platforms=android` limita las plataformas generadas.
- `--project-name agrodiversa` establece el nombre del paquete Dart, aunque la carpeta se llame `app`.
- `--empty` crea una aplicación mínima en lugar del ejemplo tradicional del contador.

Si necesitas revisar las opciones disponibles en tu instalación, ejecuta `flutter create --help`.

### 2. Obtener dependencias y ejecutar

Desde `agrodiversa/app/`:

~~~bash
flutter pub get
flutter devices
flutter run
~~~

Si Flutter detecta varios dispositivos, selecciona el Android que preparaste. También puedes indicar su identificador con `flutter run -d DEVICE_ID`, sustituyendo DEVICE_ID por el identificador real de `flutter devices`.

La primera construcción puede descargar dependencias de Flutter y Gradle y tardar más que las siguientes. No cierres el proceso mientras la aplicación se instala.

Observa la pantalla inicial generada por tu versión del SDK. Su apariencia exacta puede variar entre versiones; no es todavía el diseño de AgroDiversa.

### 3. Detener y volver a ejecutar

Con `flutter run` activo en la terminal, pulsa `q` para detener la sesión. Ejecuta de nuevo `flutter run` y observa la diferencia respecto a la primera construcción.

**Ejercicio:** identifica el dispositivo elegido y describe qué ocurrió entre el comando y la aparición de la pantalla. ¿En qué momento se creó el código y en cuál se ejecutó?

### Comprobación

El proyecto debe existir dentro de `agrodiversa/app/` y poder ejecutarse en Android sin depender del proyecto de ejemplo de otra persona.

---

## Práctica 1.3 — Comprender la estructura del proyecto (45 min)

### 1. Explorar los archivos

Desde el editor abre la carpeta `app/`. Encontrarás una estructura semejante a esta; el contenido exacto depende de la plantilla de Flutter:

~~~text
app/
├── android/
│   └── app/
│       └── src/
│           └── main/
│               └── AndroidManifest.xml
├── lib/
│   └── main.dart
├── test/                 (se creará si no existe)
├── analysis_options.yaml
├── pubspec.yaml
├── pubspec.lock
├── .gitignore
└── README.md
~~~

| Archivo o carpeta | Función |
|---|---|
| lib/main.dart | Punto de entrada de la aplicación Dart |
| lib/ | Código Dart de la aplicación |
| android/ | Configuración e integración con Android |
| test/ | Pruebas automatizadas |
| pubspec.yaml | Nombre, versión, entorno y dependencias del proyecto |
| pubspec.lock | Versiones resueltas de las dependencias |
| analysis_options.yaml | Reglas de análisis estático |
| .gitignore | Archivos que Git debe ignorar |

No edites los archivos generados en `build/` o `.dart_tool/`. Pueden regenerarse al construir u obtener dependencias. Tampoco copies manualmente el SDK dentro del repositorio.

### 2. Comprender pubspec.yaml

Abre `pubspec.yaml`. Comprueba que el campo `name` sea `agrodiversa`. Ajusta la descripción, versión y restricción de Dart conservando las dependencias y las opciones generadas que ya existan.

Estos son fragmentos de referencia; no reemplaces todo el archivo con ellos:

~~~yaml
name: agrodiversa
description: Mobile explorer of Colombian agricultural observations.
publish_to: none
version: 0.1.0+1

environment:
  sdk: '>=3.10.0 <4.0.0'
~~~

Comprueba que las secciones de dependencias incluyan estas entradas (sin duplicar claves YAML):

~~~yaml
dependencies:
  flutter:
    sdk: flutter

dev_dependencies:
  flutter_test:
    sdk: flutter

flutter:
  uses-material-design: true
~~~

Conserva otras entradas generadas, como reglas de lint, si existen. Todavía no necesitas paquetes de HTTP ni gestión de estado adicionales. En este laboratorio utilizaremos únicamente componentes proporcionados por Flutter.

- `name` identifica el paquete, no el texto que el usuario ve bajo el icono.
- `version` contiene la versión de la aplicación y su número de compilación.
- `environment` define qué versiones de Dart admite el proyecto.
- `dependencies` contiene dependencias utilizadas por la aplicación.
- `dev_dependencies` contiene herramientas y dependencias de desarrollo.
- `publish_to: none` evita una publicación accidental del paquete en pub.dev.

La indentación en YAML representa jerarquía. Usa espacios, no tabulaciones.

Ejecuta:

~~~bash
flutter pub get
~~~

### 3. Configurar el nombre visible en Android

Abre `android/app/src/main/AndroidManifest.xml` y localiza el atributo `android:label` del elemento `application`. Cambia solo su valor:

~~~xml
android:label="AgroDiversa"
~~~

No reemplaces el manifiesto completo ni modifiques todavía el identificador de la aplicación Android. El nombre de paquete Dart, el identificador Android, el nombre visible en el lanzador y el título de una pantalla cumplen propósitos diferentes.

El cambio del manifiesto necesita detener y volver a ejecutar la aplicación para que Android utilice la nueva configuración.

### Laboratorio de errores

En cada experimento modifica una copia o conserva el contenido correcto antes de cambiarlo. Restaura el archivo al terminar.

1. Introduce una indentación inválida en `pubspec.yaml` y ejecuta `flutter pub get`. Localiza el problema.
2. Cambia temporalmente el import de Flutter en `main.dart` por una ruta inexistente. Ejecuta `flutter analyze` y lee el diagnóstico.
3. Restaura los archivos, ejecuta `flutter pub get` y comprueba que el análisis no conserva esos errores.

### Comprobación

Explica qué archivo modificarías para cambiar el nombre del paquete, cuál para declarar una dependencia y cuál para cambiar el nombre visible en Android.

---

## Práctica 1.4 — Construir la pantalla inicial (45 min)

### 1. Del programa de consola al árbol de widgets

En Dart de consola, `main()` era el punto de entrada y utilizabas `print()` para presentar información. En Flutter, `main()` sigue siendo el punto de entrada, pero `runApp()` recibe el widget raíz de la interfaz.

Un widget describe una parte de la interfaz. Los widgets se combinan formando un árbol: un widget puede contener otros widgets. Flutter construye y actualiza la representación visual a partir de esas descripciones.

Reemplaza el contenido de `lib/main.dart` por:

~~~dart
import 'package:flutter/material.dart';

void main() {
  runApp(const AgroDiversaApp());
}

class AgroDiversaApp extends StatelessWidget {
  const AgroDiversaApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'AgroDiversa',
      home: Scaffold(
        appBar: AppBar(
          title: const Text('AgroDiversa'),
        ),
        body: const Center(
          child: Text('Explore agricultural observations.'),
        ),
      ),
    );
  }
}
~~~

Ejecuta `flutter run`. Debes ver una barra superior con el título AgroDiversa y un mensaje centrado en la pantalla.

### 2. Leer el código

~~~text
AgroDiversaApp
└── MaterialApp
    └── Scaffold
        ├── AppBar
        │   └── Text
        └── Center
            └── Text
~~~

- `AgroDiversaApp` es una clase que representa nuestro widget raíz.
- `StatelessWidget` describe una interfaz sin estado mutable propio.
- `build()` devuelve una descripción de la interfaz; Flutter puede llamarlo varias veces.
- `MaterialApp` proporciona la estructura general de una aplicación Material.
- `Scaffold` proporciona regiones comunes de una pantalla, como la barra superior y el cuerpo.
- `Center` centra su hijo; `Text` representa texto.
- `const` permite construir objetos constantes cuando los argumentos lo permiten.

Observa que no usamos `print()` para mostrar el mensaje en la pantalla. Los constructores nombrados de Dart y la composición de objetos que ya conoces se utilizan ahora para combinar widgets.

### 3. Personalizar la pantalla

Dentro de `MaterialApp`, añade el argumento `theme`, antes de `home`:

~~~dart
theme: ThemeData(
  colorScheme: ColorScheme.fromSeed(
    seedColor: const Color(0xFF286044),
  ),
  useMaterial3: true,
),
~~~

La semilla de color corresponde a la que utiliza la aplicación de referencia. Flutter genera una combinación de colores para el tema. No todos los widgets necesariamente mostrarán el color semilla de forma directa.

**Ejercicio:** cambia temporalmente el texto central y la semilla de color. Comprueba qué cambia y restaura el color original. Después sustituye el texto central por un mensaje propio que describa el propósito de la aplicación.

### 4. Hot Reload y Hot Restart

Con la aplicación ejecutándose en modo debug desde la terminal:

| Acción | Tecla | Comportamiento |
|---|---|---|
| Hot Reload | r | Actualiza el código Dart compatible y reconstruye la interfaz, conservando el estado cuando es posible |
| Hot Restart | R | Reinicia la ejecución Dart y vuelve a crear el estado |
| Detener y ejecutar otra vez | q, luego flutter run | Inicia una nueva sesión; necesario para ciertos cambios nativos o de configuración |

Modifica un texto, guarda y pulsa `r`. Observa el resultado. Repite con `R`. Esta primera pantalla no contiene estado mutable, por lo que ambas operaciones pueden parecer iguales visualmente; estudiarás la diferencia práctica al introducir estado.

### Depuración

Cambia intencionalmente `Text` por `Tex` en un solo lugar. Observa el error de compilación o del analizador, identifica el nombre incorrecto, restáuralo y vuelve a aplicar Hot Reload.

### Comprobación

Dibuja el árbol de widgets de la pantalla y explica qué responsabilidad tiene cada nivel. No necesitas memorizar todos los widgets de Flutter: aprende a leer su composición.

---

## Práctica 1.5 — Verificar y versionar el proyecto (40 min)

### 1. Formatear y analizar

Desde `app/` ejecuta:

~~~bash
dart format lib
flutter analyze
~~~

El formateador organiza el código; el analizador detecta problemas de sintaxis, tipos y reglas estáticas. Ninguno demuestra por sí solo que la pantalla se comporte correctamente.

### 2. Crear la primera prueba de widgets

Una prueba de widgets permite construir la interfaz en un entorno de pruebas y comprobar elementos sin abrir un emulador.

Si la plantilla generó una prueba del contador o de otra pantalla, reemplázala por la siguiente. Crea `test/widget_test.dart` si no existe:

~~~dart
import 'package:agrodiversa/main.dart';
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('Shows the AgroDiversa title and initial message', (tester) async {
    await tester.pumpWidget(const AgroDiversaApp());

    expect(find.widgetWithText(AppBar, 'AgroDiversa'), findsOneWidget);
    expect(
      find.text('Explore agricultural observations.'),
      findsOneWidget,
    );
  });
}
~~~

Restaura primero el mensaje original de la práctica 1.4 para ejecutar esta prueba sin cambios.

- `testWidgets()` define un escenario de prueba de interfaz.
- `pumpWidget()` monta el árbol de widgets en el entorno de prueba.
- `find` localiza widgets de acuerdo con un criterio.
- `expect()` comprueba que el resultado coincide con lo esperado.
- `findsOneWidget` exige encontrar exactamente un widget.

Ejecuta:

~~~bash
dart format lib test
flutter analyze
flutter test
~~~

Cambia temporalmente el mensaje de la pantalla sin cambiar la expectativa de la prueba. Ejecuta de nuevo `flutter test` y observa el fallo. Restaura el mensaje o actualiza la expectativa si el nuevo texto es un requisito deliberado.

La prueba comprueba la presencia de elementos concretos; no verifica la instalación en Android ni las conexiones con servicios externos.

### 3. Guardar el proyecto en Git

Regresa a la raíz de tu repositorio individual, fuera de `agrodiversa/app/`. Comprueba:

~~~bash
git rev-parse --show-toplevel
git status
git remote -v
~~~

Si ya tienes el repositorio individual de los laboratorios Dart, reutilízalo. Si no tienes repositorio todavía, ejecuta `git init -b main` desde la raíz de tu espacio de trabajo y crea un repositorio vacío en tu cuenta de GitHub. Configura el remoto con la URL real de ese repositorio:

~~~bash
git remote add origin https://github.com/YOUR_USERNAME/agrodiversa-learning.git
~~~

Sustituye YOUR_USERNAME por tu usuario y utiliza el nombre real de tu repositorio. No añadas otro origin si ya existe. No publiques contraseñas, tokens ni rutas locales de herramientas.

Verifica que `git status` muestre el avance esperado y que el archivo `app/.gitignore` excluya las carpetas de compilación y caché. Si Git informa de un repositorio incrustado, detente y revisa dónde se inicializó Git antes de añadirlo.

Actualiza el README de la raíz con el nombre del laboratorio, las versiones utilizadas, la ruta `agrodiversa/app/`, los comandos de ejecución y el estado de las verificaciones.

Desde la raíz individual, añade únicamente el proyecto móvil y el README:

~~~bash
git add agrodiversa/app README.md
git diff --cached --stat
git diff --cached --name-only
git commit -m "feat: initialize AgroDiversa Flutter app"
git push
~~~

Si la rama todavía no tiene una rama remota asociada, consulta su nombre con `git branch --show-current` y utiliza `git push -u origin BRANCH_NAME`, reemplazando BRANCH_NAME por ese nombre. Si Git solicita autenticación, utiliza el procedimiento oficial de GitHub; no escribas credenciales en el README.

Conserva `pubspec.lock` en Git para una aplicación y evita añadir archivos de caché, APK generados o SDK locales.

### Comprobación

Abre tu repositorio en GitHub y confirma que el commit y los archivos están publicados. Explica la diferencia entre `git add`, `git commit` y `git push`.

---

## Práctica 1.6 — Reto integrador: base ejecutable de AgroDiversa (65 min)

Transforma el ejercicio anterior en la base que utilizarás durante toda la ruta móvil. El reto no consiste en copiar la aplicación final: debes construir y explicar una versión mínima que funcione.

### Etapa 1 — Separar el arranque de la pantalla (15 min)

En `lib/main.dart` conserva `main()` y la clase `AgroDiversaApp`. Extrae el `Scaffold` a una clase `ExplorationPage` que extienda `StatelessWidget`, dentro del mismo archivo.

El widget raíz debe contener el tema y utilizar la página como su propiedad `home`:

~~~dart
home: const ExplorationPage(),
~~~

La página debe tener un constructor constante que reciba `super.key` y un método `build()` que devuelva el `Scaffold`. Completa la implementación usando lo aprendido en la práctica 1.4.

Separar ambos widgets permite que el widget raíz se ocupe de la configuración general y la página de su contenido. No necesitas introducir carpetas ni capas que todavía no tienen responsabilidades.

### Etapa 2 — Presentar el propósito de la aplicación (15 min)

Construye una pantalla con los siguientes elementos:

- Barra superior titulada `AgroDiversa`.
- Mensaje principal `Explore the Colombian countryside`.
- Texto descriptivo `Explore agricultural observations by municipality and year.`
- Mensaje de estado `Data access is not configured yet.`

Utiliza `SafeArea` para respetar áreas reservadas por el sistema, un `ListView` para permitir desplazamiento en pantallas pequeñas y `Padding` o su propiedad `padding` para dejar espacio alrededor del contenido. Consulta los constructores en la documentación de widgets. Puedes usar `SizedBox` para separar elementos.

El mensaje de estado es importante: esta versión aún no consulta ningún servicio. No muestres resultados ficticios como si fueran información real.

### Etapa 3 — Adaptar las pruebas al resultado final (15 min)

Actualiza `test/widget_test.dart` para verificar el título, el mensaje principal y el aviso de datos no configurados. Mantén el import del paquete `agrodiversa`.

Añade otro escenario que construya `ExplorationPage` dentro de un `MaterialApp` y compruebe que el contenido de la página es desplazable:

~~~dart
await tester.pumpWidget(
  const MaterialApp(home: ExplorationPage()),
);
expect(find.byType(ListView), findsOneWidget);
~~~

El código anterior es el cuerpo de un escenario `testWidgets`, no un archivo completo. Escribe un nombre de prueba que indique qué comportamiento verificas. No dependas de la posición exacta de un texto en píxeles.

### Etapa 4 — Comprobar la aplicación en Android (10 min)

Desde `app/` ejecuta:

~~~bash
flutter pub get
dart format lib test
flutter analyze
flutter test
flutter run
~~~

Comprueba los resultados en el emulador o teléfono. Si es posible, utiliza una pantalla pequeña o cambia la orientación y comprueba que el contenido se pueda leer.

| Caso | Acción | Resultado esperado |
|---|---|---|
| A — Arranque | Ejecutar en Android | Se abre la pantalla AgroDiversa |
| B — Identidad | Buscar el icono en el lanzador | Nombre visible AgroDiversa |
| C — Contenido | Abrir la pantalla | Título, descripción y aviso de estado correctos |
| D — Pantalla pequeña | Usar un tamaño reducido y desplazarse si hace falta | Contenido accesible sin desbordamiento visible |
| E — Pruebas | Ejecutar flutter test | Escenarios aprobados |
| F — Análisis | Ejecutar flutter analyze | Sin errores ni advertencias pendientes |

No marques un caso como aprobado si no lo ejecutaste. Registra el resultado real.

### Etapa 5 — Guardar y documentar el avance (10 min)

Revisa los cambios con `git diff` y `git status` desde la raíz del repositorio. Actualiza el README principal, crea un commit que describa el resultado (por ejemplo, `feat: add AgroDiversa exploration shell`) y publica los cambios.

La aplicación debe conservarse en la misma carpeta para el laboratorio siguiente.

### Reto de transferencia — Aplicar la base a otra temática

Sin modificar el proyecto AgroDiversa que continuarás utilizando, diseña en papel o en una copia de práctica la pantalla inicial de una aplicación móvil de tu elección. Define su nombre, propósito, tema visual, mensaje inicial y dos comprobaciones de interfaz. Explica qué componentes de AgroDiversa puedes reutilizar y cuáles necesitan adaptarse.

## Lista de comprobación final

- [ ] Flutter y el entorno Android son compatibles con el proyecto.
- [ ] El proyecto se llama `agrodiversa` y se encuentra en `agrodiversa/app/`.
- [ ] La aplicación se ejecuta en un dispositivo Android.
- [ ] `AgroDiversaApp` configura el tema y `ExplorationPage` representa la pantalla.
- [ ] La pantalla indica que el acceso a datos aún no está configurado.
- [ ] Los identificadores y los nombres de archivos están en inglés.
- [ ] El análisis estático y las pruebas se ejecutaron correctamente.
- [ ] El repositorio individual conserva los laboratorios previos y el nuevo avance.
- [ ] El README principal permite comprender y ejecutar el proyecto.
- [ ] No se publicaron archivos generados de compilación, SDK locales ni credenciales.

## Entregables

De acuerdo con las [indicaciones generales de la ruta](../../README.md), entrega:

1. **Enlace al repositorio individual acumulativo:** incluye el código fuente de la aplicación, las pruebas, el README actualizado y commits significativos del avance.
2. **Informe PDF adjunto:** describe las funcionalidades terminadas, las versiones del entorno, las decisiones técnicas, los resultados de las verificaciones y la evolución del código mediante GitHub. Incluye evidencia de la aplicación ejecutándose y responde las cinco preguntas de análisis de la sección siguiente. No es necesario repetir todo el código ni adjuntar capturas de cada comando.

El informe se prepara después de las 4,5 horas de trabajo práctico.

## Preguntas de análisis (evaluables)

Responde con tus palabras y relaciona cada respuesta con una situación observada en tu proyecto.

1. ¿Por qué Flutter incluye Dart pero necesita herramientas adicionales para construir y ejecutar una aplicación Android? Explica un diagnóstico de tu entorno.
2. ¿Qué diferencias existen entre el nombre del paquete Dart, el nombre visible en Android y el título de una pantalla? Indica dónde configuraste cada elemento.
3. ¿Cómo se relacionan `main()`, `runApp()`, `build()` y el árbol de widgets? Explica por qué la separación entre `AgroDiversaApp` y `ExplorationPage` facilita el desarrollo posterior.
4. ¿En qué situación utilizarías Hot Reload, Hot Restart o detener y ejecutar de nuevo? Describe un ejemplo y sus límites.
5. ¿Qué demuestra una prueba de widgets que no demuestra `flutter analyze`? Explica el fallo intencional que provocaste y qué evidencia adicional aporta ejecutar la aplicación en Android.

## Referencias oficiales

- [Instalar Flutter](https://docs.flutter.dev/install)
- [Configurar el desarrollo Android](https://docs.flutter.dev/platform-integration/android/setup)
- [Crear una aplicación Flutter](https://docs.flutter.dev/reference/create-new-app)
- [Referencia de la CLI de Flutter](https://docs.flutter.dev/reference/flutter-cli)
- [Introducción a los widgets](https://docs.flutter.dev/ui/widgets-intro)
- [Hot Reload](https://docs.flutter.dev/tools/hot-reload)
- [Introducción a las pruebas de widgets](https://docs.flutter.dev/cookbook/testing/widget/introduction)
- [Archivo pubspec de Dart](https://dart.dev/tools/pub/pubspec)
- [Documentación de Git](https://git-scm.com/docs)
- [Repositorio de referencia de AgroDiversa](https://github.com/ethan-fullstack/agrodiversa)

## Siguiente laboratorio

En el Laboratorio 02 de AgroDiversa ampliarás la pantalla con Material 3, una estructura visual de exploración, componentes reutilizables, campos de selección y localización al español de Colombia. Todavía trabajarás con una interfaz controlada antes de conectar la fuente externa.
