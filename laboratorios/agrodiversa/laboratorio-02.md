# AgroDiversa · Laboratorio 02 — Construcción de la interfaz gráfica con Flutter

En el [Laboratorio 01](laboratorio-01.md) creaste la aplicación Android, separaste el widget raíz `AgroDiversaApp` de la pantalla `ExplorationPage` y comprobaste que ambos se ejecutaban correctamente.

Ahora transformarás esa pantalla inicial en una interfaz de exploración agrícola con Material 3, cuatro selectores, botones, textos informativos y componentes reutilizables. Aprenderás a construir una interfaz que responde a las acciones del usuario antes de conectarla a una fuente de datos.

Las opciones de este laboratorio son **datos de demostración**: sirven para probar la interfaz, no acreditan disponibilidad de registros agrícolas. Los selectores todavía son independientes, no consultan una API y no generan observaciones reales. Los modelos tipados, las consultas remotas y los filtros dependientes se incorporarán en los siguientes laboratorios.

## Ruta del laboratorio

| Práctica | Aprendizaje principal | Duración |
|---|---|---:|
| 2.1 | Material 3, tema y localización al español de Colombia | 40 min |
| 2.2 | Composición de widgets, jerarquía visual y diseño desplazable | 45 min |
| 2.3 | Selectores, opciones y componentes reutilizables | 45 min |
| 2.4 | Estado local, eventos, callbacks y reconstrucción | 45 min |
| 2.5 | Botones, limpieza de selecciones y pruebas de widgets | 40 min |
| 2.6 | Reto integrador: interfaz de exploración agrícola | 55 min |
| **Total** | | **270 min (4,5 h)** |

Al finalizar podrás:

- Utilizar Material 3 y aplicar estilos coherentes mediante `ThemeData`.
- Configurar el idioma español de Colombia para los componentes de Flutter.
- Organizar una pantalla mediante `Scaffold`, `SafeArea`, `ListView`, `Column`, `Padding` y `SizedBox`.
- Comprender las restricciones de tamaño y prevenir desbordamientos.
- Diferenciar la descripción inmutable de un widget del estado que cambia durante la interacción.
- Construir un selector reutilizable mediante parámetros y callbacks.
- Actualizar una interfaz mediante `setState()` sin realizar operaciones dentro de `build()`.
- Habilitar y deshabilitar acciones según las selecciones disponibles.
- Restablecer un formulario y verificar su comportamiento con pruebas.
- Identificar qué partes de un prototipo pueden conservarse al incorporar datos reales.

## Preparación

Continúa sobre **la misma aplicación** del laboratorio anterior, dentro de tu repositorio individual. No ejecutes otra vez `flutter create`.

Desde `agrodiversa/app/`:

~~~bash
flutter --version
flutter pub get
flutter analyze
flutter test
flutter run
~~~

Comprueba que funciona la base del LAB01 antes de modificarla. La aplicación de referencia requiere Dart `>=3.10.0 <4.0.0`. Utiliza un Flutter estable compatible que admita el parámetro `initialValue` de `DropdownButtonFormField`. Consulta la [referencia de la API](https://api.flutter.dev/flutter/material/DropdownButtonFormField/DropdownButtonFormField.html) si tu SDK es anterior. No combines el parámetro antiguo `value` con `initialValue`.

Conserva los commits anteriores. Crearás o modificarás estos archivos:

~~~text
app/
├── lib/
│   ├── main.dart
│   └── ui/
│       └── widgets/
│           └── filter_picker.dart
├── test/
│   └── widget_test.dart
└── pubspec.yaml
~~~

En este laboratorio se mantiene `ExplorationPage` en `main.dart`, como en el proyecto de referencia. Extraerás solamente el componente reutilizable que lo necesita. Los identificadores, comentarios, nombres de archivos y mensajes técnicos estarán en inglés; los textos visibles de la interfaz se escribirán en español porque ese es el idioma del producto.

---

## Práctica 2.1 — Tema, Material 3 y localización (40 min)

### 1. Diferenciar un widget de su estilo

Un botón representa una acción; el tema define, entre otros aspectos, sus colores, tipografía y apariencia. Si cada pantalla declara su propio conjunto de estilos, mantener una identidad coherente resulta más difícil.

Abre `lib/main.dart`. Dentro de `MaterialApp`, conserva el tema iniciado en el LAB01:

~~~dart
theme: ThemeData(
  colorScheme: ColorScheme.fromSeed(
    seedColor: const Color(0xFF286044),
  ),
  useMaterial3: true,
),
~~~

`ColorScheme.fromSeed` construye una familia de colores relacionados. `0xFF286044` es un entero hexadecimal en formato ARGB: los primeros dos dígitos después de 0x representan opacidad y los restantes representan rojo, verde y azul.

**Ejercicio:** cambia temporalmente la semilla a `Color(0xFF345995)`. Compara el botón, la barra superior y otros elementos que utilicen el tema. Restaura la semilla original. No esperes que todos los componentes tengan exactamente el color de la semilla.

### 2. Incorporar la localización de Flutter

Traducir los textos de tu aplicación no cambia automáticamente el idioma de todos los componentes del framework. Flutter necesita delegados de localización para proporcionar, por ejemplo, etiquetas de accesibilidad y textos propios de Material.

En `pubspec.yaml`, añade `flutter_localizations` dentro de la sección existente de dependencias:

~~~yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_localizations:
    sdk: flutter
~~~

No elimines las demás dependencias ni crees una segunda clave `dependencies`.

Ejecuta:

~~~bash
flutter pub get
~~~

Añade al principio de `main.dart`:

~~~dart
import 'package:flutter/material.dart';
import 'package:flutter_localizations/flutter_localizations.dart';
~~~

Conserva `main()` y reemplaza solo la clase raíz por:

~~~dart
class AgroDiversaApp extends StatelessWidget {
  const AgroDiversaApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'AgroDiversa',
      locale: const Locale('es', 'CO'),
      supportedLocales: const [Locale('es', 'CO')],
      localizationsDelegates: GlobalMaterialLocalizations.delegates,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF286044),
        ),
        useMaterial3: true,
      ),
      home: const ExplorationPage(),
    );
  }
}
~~~

- `Locale('es', 'CO')` representa español con región Colombia.
- `supportedLocales` declara los idiomas admitidos por la aplicación.
- `localizationsDelegates` permite obtener recursos localizados del framework.
- Los textos propios, como 'Buscar observaciones', deben escribirse o traducirse explícitamente. No se traducen por agregar estos delegados.

Esta configuración fija el idioma de la aplicación, en lugar de seguir automáticamente el idioma del dispositivo. Es el comportamiento del proyecto de referencia. Todavía no necesitas archivos ARB ni generación de traducciones para varios idiomas.

Detén y vuelve a ejecutar la aplicación después de añadir la dependencia.

### 3. Obtener estilos desde el contexto

Dentro de la pantalla `ExplorationPage`, reemplaza el texto principal por:

~~~dart
Text(
  'Explora el campo colombiano',
  style: Theme.of(context).textTheme.headlineMedium,
),
~~~

`BuildContext` permite localizar información disponible en el árbol de widgets, como el tema. La pantalla está debajo de `MaterialApp` y por eso puede consultar su configuración.

Prueba `titleMedium`, `bodyLarge` y `headlineMedium`. Explica qué jerarquía comunica cada uno y conserva `headlineMedium` para el encabezado.

### Laboratorio de errores

1. Retira temporalmente el import de `flutter_localizations` y ejecuta `flutter analyze`. Identifica el nombre que ya no se reconoce.
2. Restaura el import. Cambia el texto principal al inglés sin cambiar el locale. Comprueba que no se traduce automáticamente.
3. Recupera la configuración original y comprueba el análisis.

### Comprobación

Explica qué diferencias existen entre la identidad visual, el locale, los delegados de localización y los textos que tú escribes en un widget.

---

## Práctica 2.2 — Composición y distribución de la pantalla (45 min)

### 1. Diseñar antes de programar

La pantalla tendrá cinco regiones, dentro de una estructura desplazable:

~~~text
Scaffold
├── AppBar: AgroDiversa
└── SafeArea
    └── ListView
        ├── Heading and description
        ├── Preview notice
        ├── Filter controls
        ├── Search and clear actions
        └── Source notice
~~~

Un `Scaffold` organiza regiones habituales de una pantalla. `SafeArea` evita que el contenido quede debajo de áreas reservadas por el sistema. `ListView` permite recorrer el contenido cuando supera la altura disponible.

### 2. Construir el contenido vertical

Reemplaza la clase `ExplorationPage` por la siguiente versión. No reemplaces `AgroDiversaApp` ni los imports anteriores.

~~~dart
class ExplorationPage extends StatelessWidget {
  const ExplorationPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('AgroDiversa'),
      ),
      body: SafeArea(
        child: ListView(
          padding: const EdgeInsets.all(20),
          children: [
            Text(
              'Explora el campo colombiano',
              style: Theme.of(context).textTheme.headlineMedium,
            ),
            const SizedBox(height: 8),
            const Text(
              'Selecciona territorio y año para explorar observaciones agrícolas.',
            ),
            const SizedBox(height: 24),
            Card(
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      'Modo de demostración',
                      style: Theme.of(context).textTheme.titleMedium,
                    ),
                    const SizedBox(height: 8),
                    const Text(
                      'Las opciones son de prueba. No se consultan datos reales.',
                    ),
                  ],
                ),
              ),
            ),
            const SizedBox(height: 24),
            const Text('Aquí se incorporarán los filtros.'),
            const SizedBox(height: 24),
            const Text('Fuente prevista: UPRA · EVA · datos.gov.co'),
          ],
        ),
      ),
    );
  }
}
~~~

Ejecuta y observa:

- `ListView` recibe una lista de hijos y proporciona desplazamiento vertical.
- `Column` distribuye hijos verticalmente, pero no proporciona desplazamiento por sí sola.
- `Padding` añade espacio alrededor de su hijo.
- `SizedBox(height: 8)` reserva una separación vertical.
- `Card` agrupa información relacionada mediante un contenedor Material.
- `CrossAxisAlignment.start` alinea los hijos al inicio del eje transversal.

**Ejercicio:** modifica el padding de 20 a 4 y después a 32. Compara la legibilidad. Restaura 20. Ajusta las separaciones para distinguir el encabezado, el formulario y las notas, sin recurrir a alturas fijas para el texto.

### 3. Row, Column y espacio disponible

Dentro de la tarjeta, sustituye temporalmente su `Column` por esta composición:

~~~dart
Row(
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [
    const Icon(Icons.info_outline),
    const SizedBox(width: 12),
    Expanded(
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            'Modo de demostración',
            style: Theme.of(context).textTheme.titleMedium,
          ),
          const SizedBox(height: 8),
          const Text(
            'Las opciones son de prueba. No se consultan datos reales.',
          ),
        ],
      ),
    ),
  ],
),
~~~

`Row` distribuye los hijos horizontalmente; `Expanded` asigna al bloque de texto el espacio restante dentro de esa fila. El texto puede ocupar varias líneas.

**Experimento:** elimina temporalmente `Expanded` dejando su `Column` como hijo directo de la fila. Reduce el ancho de la pantalla o utiliza un texto más largo. Observa el posible aviso de desbordamiento y restaura `Expanded`.

No introduzcas un `Expanded` directamente en un `ListView`: está pensado para hijos de `Row`, `Column` o `Flex` y necesita restricciones apropiadas en el eje principal.

### 4. Inspeccionar el resultado

Abre Flutter DevTools o Flutter Inspector desde tu editor. Selecciona un widget del encabezado y localiza su posición en el árbol. Cambia la orientación del emulador y verifica que puedas desplazarte hasta el último texto.

**Ejercicio:** sustituye temporalmente el `ListView` por una `Column` envuelta en `Padding` equivalente. Observa qué ocurre cuando el contenido ya no cabe. Recupera el `ListView`. El objetivo es elegir un contenedor por su comportamiento, no ocultar errores reduciendo indiscriminadamente el tamaño de letra.

### Comprobación

Dibuja el árbol actual. Explica qué widget controla el margen interior, cuál permite desplazamiento y cuál permite que el texto de la tarjeta ocupe el espacio horizontal disponible.

---

## Práctica 2.3 — Selectores y componentes reutilizables (45 min)

### 1. Representar opciones sin conectarse a una fuente

Cada opción tiene un valor interno y una etiqueta visible. Aunque la etiqueta sea igual al valor en algunos casos, cumplen responsabilidades diferentes.

Usaremos los siguientes mapas constantes dentro de `ExplorationPage` (más adelante se moverán al estado de la pantalla):

~~~dart
static const departmentOptions = {
  '05': 'Antioquia',
  '25': 'Cundinamarca',
};

static const municipalityOptions = {
  '05001': 'Medellín · 05001',
  '25386': 'La Mesa · 25386',
};

static const yearOptions = {
  '2024': '2024',
  '2025': '2025',
};

static const cropOptions = {
  '': 'Todos los cultivos',
  'coffee': 'Café',
  'plantain': 'Plátano',
};
~~~

Estos nombres y códigos sirven exclusivamente para demostrar la estructura de las opciones. La disponibilidad por municipio y año, y la relación entre cada departamento y sus municipios, no se comprueban todavía. Los identificadores de cultivo son locales e ilustrativos, no identificadores oficiales de la API.

Los códigos territoriales son `String`, no enteros: convertir '05001' en un número perdería su cero inicial. El valor vacío del último mapa representa una elección explícita de todos los cultivos; `null` representa que no se ha seleccionado ninguna opción.

### 2. Construir un primer selector

Reemplaza el texto 'Aquí se incorporarán los filtros.' por:

~~~dart
DropdownButtonFormField<String>(
  isExpanded: true,
  decoration: const InputDecoration(
    labelText: 'Departamento',
    border: OutlineInputBorder(),
  ),
  items: [
    for (final entry in departmentOptions.entries)
      DropdownMenuItem<String>(
        value: entry.key,
        child: Text(entry.value),
      ),
  ],
  onChanged: (value) {
    debugPrint('Selected department: $value');
  },
),
~~~

Abre el selector, selecciona Antioquia y observa la consola de depuración. El valor comunicado es '05', mientras la interfaz muestra 'Antioquia'.

- `DropdownButtonFormField<String>` declara el tipo de valor seleccionado.
- `DropdownMenuItem<String>` describe una opción.
- `InputDecoration` controla la etiqueta y el contorno.
- `isExpanded` permite aprovechar el ancho disponible.
- `onChanged` recibe el valor elegido. Con `null` como callback, el selector queda deshabilitado.

El campo mantiene internamente su selección como un `FormField`. En la práctica siguiente, la pantalla también conservará los valores que necesita para decidir cuándo habilitar una acción.

### 3. Extraer un componente

Repetir todo el código para cuatro selectores produciría cuatro lugares donde modificar el estilo y el comportamiento. Extrae la parte común sin mezclarla con datos territoriales ni reglas de negocio.

Crea `lib/ui/widgets/filter_picker.dart`:

~~~dart
import 'package:flutter/material.dart';

class FilterPicker extends StatelessWidget {
  const FilterPicker({
    super.key,
    required this.label,
    required this.options,
    required this.onChanged,
  });

  final String label;
  final Map<String, String> options;
  final ValueChanged<String?>? onChanged;

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(bottom: 16),
      child: DropdownButtonFormField<String>(
        isExpanded: true,
        decoration: InputDecoration(
          labelText: label,
          border: const OutlineInputBorder(),
        ),
        items: [
          for (final entry in options.entries)
            DropdownMenuItem<String>(
              value: entry.key,
              child: Text(
                entry.value,
                overflow: TextOverflow.ellipsis,
              ),
            ),
        ],
        onChanged: options.isEmpty ? null : onChanged,
      ),
    );
  }
}
~~~

Este componente no sabe qué es un departamento ni cómo obtener información de una API. Recibe las opciones y comunica la interacción a quien lo utiliza. La responsabilidad del campo consiste en presentar una selección.

`ValueChanged<String?>` representa una función que recibe un valor de tipo `String?`. El segundo signo `?` permite que la propia función sea nula, lo que representa un selector deshabilitado. No confundas un callback nulo con un callback que recibe un valor nulo.

### 4. Reutilizar el componente

Importa el archivo desde `main.dart`:

~~~dart
import 'ui/widgets/filter_picker.dart';
~~~

Sustituye el primer selector por:

~~~dart
FilterPicker(
  label: 'Departamento',
  options: departmentOptions,
  onChanged: (value) {
    debugPrint('Department: $value');
  },
),
FilterPicker(
  label: 'Municipio · código DANE',
  options: municipalityOptions,
  onChanged: (value) {
    debugPrint('Municipality: $value');
  },
),
~~~

**Ejercicio:** agrega el selector de año y el de cultivo opcional utilizando el mismo componente. No copies la implementación de `DropdownButtonFormField` dentro de la pantalla.

### Depuración

- Pasa temporalmente un mapa vacío a un selector. Debe aparecer deshabilitado.
- Pasa `onChanged: null` a otro selector. Comprueba la diferencia entre un campo deshabilitado y uno que permite elegir.
- Utiliza una etiqueta de opción extensa. Comprueba que el texto no desborde horizontalmente y explica por qué una etiqueta demasiado recortada puede dificultar la identificación.
- Restaura las opciones y callbacks.

### Comprobación

Explica por qué no es necesario que `FilterPicker` sea un `StatefulWidget` para comunicar una selección y cómo cambiarías el diseño de todos los campos desde un único lugar.

---

## Práctica 2.4 — Estado local y eventos (45 min)

### 1. Entender qué cambia

Un widget describe una configuración. Una pantalla con selecciones necesita conservar información entre reconstrucciones. Flutter separa la configuración de un `StatefulWidget` del objeto `State` asociado.

| Elemento | Responsabilidad |
|---|---|
| StatelessWidget | Describe una interfaz a partir de sus parámetros y contexto |
| StatefulWidget | Configuración inmutable de un widget con estado asociado |
| State | Conserva los datos mutables de esa instancia |
| setState | Notifica que se modificó el estado y solicita reconstrucción |
| build | Describe la interfaz para el estado actual |

No conviertas todos los widgets en `StatefulWidget`. El componente `FilterPicker` permanece sin estado mutable propio; será la pantalla la que coordine las elecciones.

### 2. Convertir la pantalla

Conserva el cuerpo actual de `build()`, pero cambia la declaración de la pantalla por:

~~~dart
class ExplorationPage extends StatefulWidget {
  const ExplorationPage({super.key});

  @override
  State<ExplorationPage> createState() => _ExplorationPageState();
}

class _ExplorationPageState extends State<ExplorationPage> {
  String? _department;
  String? _municipality;
  String? _year;
  String? _crop;

  bool get _canPreviewSearch =>
      _department != null &&
      _municipality != null &&
      _year != null;

  // Keep the four option maps and the build method here.
}
~~~

Este fragmento muestra la nueva estructura, no una clase completa lista para ejecutar. Mueve los cuatro mapas constantes y el método `build()` anterior dentro de `_ExplorationPageState`, sustituyendo el comentario.

Los nombres que empiezan por guion bajo son privados a la biblioteca Dart. Cada selección comienza en `null`, y el getter calcula si existen las tres selecciones obligatorias. No se guarda otro booleano que pueda quedar desactualizado.

### 3. Actualizar selecciones

Cambia los callbacks de los cuatro selectores para actualizar el estado:

~~~dart
onChanged: (value) {
  setState(() {
    _department = value;
  });
},
~~~

Repite el procedimiento con `_municipality`, `_year` y `_crop`, cada uno en su campo correspondiente.

Añade temporalmente este widget después de los selectores:

~~~dart
Text(
  'Departamento: ' + (_department ?? 'Sin seleccionar'),
),
~~~

Selecciona un departamento y comprueba que el texto se actualiza. `??` permite mostrar un valor alternativo cuando la selección es nula.

Ahora retira `setState` del callback temporalmente y asigna el valor directamente. El campo puede reflejar su selección interna, pero el texto dependiente de la pantalla no tiene una reconstrucción garantizada. Restaura `setState` antes de continuar.

### 4. Mostrar una condición derivada

Agrega temporalmente:

~~~dart
Text(
  _canPreviewSearch
      ? 'Selección de demostración completa'
      : 'Selecciona departamento, municipio y año',
),
~~~

Completa las tres selecciones obligatorias y observa el cambio. Selecciona o deja sin seleccionar el cultivo: el criterio debe mantenerse igual.

**Ejercicio:** escribe una tabla de verdad con estas combinaciones:

| Departamento | Municipio | Año | Cultivo | Selección completa |
|---|---|---|---|---|
| No | No | No | No | No |
| Sí | No | Sí | Sí | No |
| Sí | Sí | Sí | No | Sí |
| Sí | Sí | Sí | Sí | Sí |

Este criterio únicamente comprueba presencia de selecciones. No asegura que la combinación exista en los datos oficiales; eso se resolverá con los filtros dependientes en otro laboratorio.

### 5. Entender la reconstrucción

Agrega temporalmente `debugPrint('Building exploration page');` al principio del método `build()`. Cambia las selecciones y observa cuántas veces puede llamarse. Retira esa impresión al terminar.

`build()` puede ejecutarse por más motivos que un cambio de selección. No realices peticiones HTTP, escritura de archivos ni llamadas a `setState` dentro de ese método para construir la interfaz.

Con una selección activa, modifica un texto y aplica Hot Reload. Después aplica Hot Restart. Explica por qué las elecciones pueden conservarse en el primer caso y se pierden al reiniciar el estado en el segundo.

### Comprobación

Explica cómo se comunica un cambio desde el selector hasta la pantalla, por qué los datos mutables se almacenan en `State` y cómo se deriva la disponibilidad de una acción a partir de las selecciones.

---

## Práctica 2.5 — Acciones, reinicio y pruebas (40 min)

### 1. Crear una acción principal

Agrega después de los selectores:

~~~dart
FilledButton.icon(
  onPressed: _canPreviewSearch ? _previewSearch : null,
  icon: const Icon(Icons.search),
  label: const Text('Buscar observaciones'),
),
~~~

Y dentro de `_ExplorationPageState`, fuera de `build()`:

~~~dart
void _previewSearch() {
  if (!_canPreviewSearch) return;

  final cropLabel = cropOptions[_crop] ?? 'Todos los cultivos';

  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(
      content: Text(
        'Demostración: ' +
            (departmentOptions[_department] ?? '') +
            ' · ' +
            (municipalityOptions[_municipality] ?? '') +
            ' · ' +
            (_year ?? '') +
            ' · ' +
            cropLabel +
            '. No se consultaron datos reales.',
      ),
    ),
  );
}
~~~

`FilledButton` representa una acción principal. Un callback nulo indica que la acción no está disponible. `ScaffoldMessenger` permite mostrar un mensaje temporal sin crear una nueva pantalla.

El mensaje de demostración confirma la interacción, no devuelve registros agrícolas. No se debe agregar un listado ficticio como si fuera una consulta exitosa.

### 2. Restablecer el formulario

El estado de selección de un `DropdownButtonFormField` también se conserva internamente. Asignar `null` a cuatro variables no garantiza por sí solo que todos los campos visuales vuelvan a su estado inicial.

Declara dentro de `_ExplorationPageState`:

~~~dart
final _formKey = GlobalKey<FormState>();
~~~

Agrupa los cuatro selectores dentro del `ListView`, sustituyendo sus cuatro posiciones individuales por un único elemento:

~~~dart
Form(
  key: _formKey,
  child: Column(
    children: [
      // Move the four existing FilterPicker widgets here.
    ],
  ),
),
~~~

Conserva los cuatro selectores y sus callbacks dentro de `children`; no dejes el comentario como único contenido. `Form` agrupa campos y `GlobalKey<FormState>` permite acceder a su estado. Cada selector inicia sin valor, que es el valor inicial al que volverá el formulario.

En la clase de estado añade:

~~~dart
void _clearFilters() {
  _formKey.currentState?.reset();

  setState(() {
    _department = null;
    _municipality = null;
    _year = null;
    _crop = null;
  });
}
~~~

Debajo del botón principal:

~~~dart
TextButton(
  onPressed: _clearFilters,
  child: const Text('Limpiar filtros'),
),
~~~

La llamada a `reset()` restaura los campos visuales, y `setState` garantiza que las variables coordinadas por la pantalla vuelvan a su estado inicial. Los callbacks de los campos también pueden ejecutarse durante el reinicio.

Prueba el ciclo completo: seleccionar, mostrar el mensaje de demostración, limpiar y volver a seleccionar. Elimina los textos temporales de depuración de la práctica 2.4.

### 3. Adaptar las pruebas del LAB01

Las pruebas anteriores contienen textos en inglés que han cambiado de manera deliberada. Actualiza las expectativas; no elimines pruebas únicamente porque fallan.

Reemplaza el contenido de `test/widget_test.dart` por:

~~~dart
import 'package:agrodiversa/main.dart';
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

Future<void> chooseOption(
  WidgetTester tester,
  String label,
  String option,
) async {
  final picker = find.widgetWithText(
    DropdownButtonFormField<String>,
    label,
  );

  await tester.ensureVisible(picker);
  await tester.tap(picker);
  await tester.pumpAndSettle();
  await tester.tap(find.text(option).last);
  await tester.pumpAndSettle();
}

void main() {
  testWidgets('Shows a localized demonstration screen', (tester) async {
    await tester.pumpWidget(const AgroDiversaApp());
    await tester.pumpAndSettle();

    expect(find.widgetWithText(AppBar, 'AgroDiversa'), findsOneWidget);
    expect(find.text('Explora el campo colombiano'), findsOneWidget);
    expect(find.text('Modo de demostración'), findsOneWidget);

    final context = tester.element(find.byType(ExplorationPage));
    expect(Localizations.localeOf(context), const Locale('es', 'CO'));
  });

  testWidgets('Search requires three selections and reset clears them', (
    tester,
  ) async {
    await tester.pumpWidget(const AgroDiversaApp());
    await tester.pumpAndSettle();

    final search = find.widgetWithText(FilledButton, 'Buscar observaciones');
    await tester.scrollUntilVisible(search, 150);

    expect(tester.widget<FilledButton>(search).onPressed, isNull);

    await chooseOption(tester, 'Departamento', 'Antioquia');
    await chooseOption(tester, 'Municipio · código DANE', 'Medellín · 05001');
    await chooseOption(tester, 'Año', '2024');

    await tester.ensureVisible(search);
    expect(tester.widget<FilledButton>(search).onPressed, isNotNull);

    await tester.tap(search);
    await tester.pumpAndSettle();
    expect(find.textContaining('No se consultaron datos reales.'), findsOneWidget);

    final clear = find.widgetWithText(TextButton, 'Limpiar filtros');
    await tester.ensureVisible(clear);
    await tester.tap(clear);
    await tester.pumpAndSettle();

    expect(tester.widget<FilledButton>(search).onPressed, isNull);

    for (final label in [
      'Departamento',
      'Municipio · código DANE',
      'Año',
      'Cultivo (opcional)',
    ]) {
      final picker = find.widgetWithText(
        DropdownButtonFormField<String>,
        label,
      );
      await tester.scrollUntilVisible(picker, 120);
      final fieldState = tester.state<FormFieldState<String>>(picker);
      expect(fieldState.value, isNull);
    }
  });
}
~~~

Para que la búsqueda de widgets sea fiable cuando un `ListView` construye hijos de manera diferida, durante estas pruebas utiliza una superficie de prueba amplia. Añade al comienzo de cada escenario, antes de `pumpWidget`:

~~~dart
tester.view.physicalSize = const Size(800, 1200);
tester.view.devicePixelRatio = 1;
addTearDown(tester.view.resetPhysicalSize);
addTearDown(tester.view.resetDevicePixelRatio);
~~~

La prueba debe poder encontrar los cuatro campos y los botones sin depender de una pantalla de teléfono concreta. La siguiente práctica verificará por separado una pantalla pequeña. `pumpAndSettle()` permite completar las animaciones del menú y del mensaje. `tester.state<FormFieldState<String>>` permite comprobar el valor interno del campo, no solo el aspecto visual.

Ejecuta:

~~~bash
dart format lib test
flutter analyze
flutter test
~~~

**Ejercicio de depuración:** elimina temporalmente la condición `_canPreviewSearch` del botón, dejando `onPressed: _previewSearch`. Comprueba qué prueba falla aunque el método todavía impida una búsqueda sin datos. Restaura la condición.

### Comprobación

Explica la diferencia entre un botón deshabilitado, un botón habilitado que no ejecuta una acción y una acción que muestra una respuesta de demostración. ¿Por qué limpiar únicamente las variables no basta para verificar un formulario?

---

## Práctica 2.6 — Reto integrador: interfaz de exploración agrícola (55 min)

Consolida las prácticas anteriores para construir una pantalla coherente, sin utilizar datos externos.

### Etapa 1 — Consolidar la composición (10 min)

Mantén esta estructura:

~~~text
AgroDiversaApp
└── ExplorationPage
    ├── AppBar
    └── SafeArea
        └── ListView
            ├── Heading and description
            ├── Demonstration notice
            ├── Form
            │   └── Column
            │       ├── FilterPicker: Departamento
            │       ├── FilterPicker: Municipio · código DANE
            │       ├── FilterPicker: Año
            │       └── FilterPicker: Cultivo (opcional)
            ├── FilledButton: Buscar observaciones
            ├── TextButton: Limpiar filtros
            └── Source notice
~~~

La pantalla debe respetar la semilla de color del LAB01, Material 3 y el locale es-CO. Conserva el aviso visible de demostración. Puedes modificar espaciados y estilos si no afectan la legibilidad.

### Etapa 2 — Revisar el estado y las responsabilidades (10 min)

Revisa que:

- `AgroDiversaApp` se ocupe de tema, localización y pantalla inicial.
- `ExplorationPage` conserve las selecciones y coordine los eventos.
- `FilterPicker` reciba opciones y callbacks sin acceder a las variables privadas de la pantalla.
- El cultivo no sea obligatorio.
- El formulario pueda volver a su estado inicial.
- No haya llamadas a APIs, consultas de red ni resultados agrícolas inventados.

Asegúrate de que los textos de depuración introducidos durante las prácticas no queden en la versión final.

### Etapa 3 — Agregar una prueba de pantalla pequeña (15 min)

Añade a `main()` del archivo de pruebas, sin eliminar los escenarios anteriores:

~~~dart
testWidgets('Small screen can reach the search action', (tester) async {
  tester.view.physicalSize = const Size(320, 568);
  tester.view.devicePixelRatio = 1;
  addTearDown(tester.view.resetPhysicalSize);
  addTearDown(tester.view.resetDevicePixelRatio);

  await tester.pumpWidget(const AgroDiversaApp());
  await tester.pumpAndSettle();

  final search = find.widgetWithText(FilledButton, 'Buscar observaciones');
  await tester.scrollUntilVisible(search, 150);
  await tester.pumpAndSettle();

  expect(search.hitTestable(), findsOneWidget);
  expect(tester.takeException(), isNull);
});
~~~

Esta prueba verifica que la acción se puede alcanzar mediante desplazamiento y que durante el escenario no se ha registrado una excepción de Flutter. No garantiza por sí sola que cualquier tamaño, orientación o escala de texto funcione correctamente.

**Reto adicional:** agrega una prueba que seleccione el cultivo Café, compruebe que el valor es 'coffee', limpie los filtros y verifique que el campo vuelve a `null`. Comprueba también que elegir solo un cultivo no habilita la búsqueda.

### Etapa 4 — Comprobar en Android (10 min)

Ejecuta desde `app/`:

~~~bash
flutter pub get
dart format lib test
flutter analyze
flutter test
flutter run
~~~

Verifica los siguientes escenarios en el dispositivo. Registra el resultado que realmente observaste.

| Caso | Acción | Resultado esperado |
|---|---|---|
| A — Inicio | Abrir la aplicación | Cuatro selectores, aviso de demostración y búsqueda deshabilitada |
| B — Selección parcial | Elegir solo un departamento | Búsqueda deshabilitada |
| C — Sin cultivo | Seleccionar Antioquia, Medellín y 2024 | Búsqueda habilitada |
| D — Cultivo opcional | Elegir Café o Todos los cultivos | La búsqueda permanece habilitada |
| E — Demostración | Pulsar Buscar observaciones | Mensaje con selección y aviso de que no se consultaron datos reales |
| F — Limpieza | Pulsar Limpiar filtros | Los cuatro campos quedan sin selección; búsqueda deshabilitada |
| G — Repetición | Elegir nuevamente después de limpiar | El flujo funciona de nuevo |
| H — Pantalla pequeña | Desplazarse hasta la nota de fuente | Contenido legible y acciones alcanzables |
| I — Orientación | Rotar el dispositivo | Se puede recorrer la pantalla |
| J — Verificación automática | Ejecutar análisis y pruebas | Sin errores pendientes; pruebas aprobadas |

También prueba una combinación incoherente de las opciones de demostración, por ejemplo Antioquia y La Mesa. El prototipo permite seleccionarla porque no implementa aún dependencia territorial. No interpretes este comportamiento como una validación geográfica ni como una consulta exitosa.

### Etapa 5 — Documentar y publicar el avance (10 min)

Desde la raíz del repositorio individual, actualiza el README con el LAB02, el resultado de las pruebas y los comandos para ejecutar la aplicación. Indica expresamente que la interfaz usa opciones de demostración y no consulta la fuente EVA.

~~~bash
git status
git diff
git add agrodiversa/app README.md
git diff --cached --stat
git commit -m "feat: build AgroDiversa exploration interface"
git push
~~~

No publiques SDK locales, carpetas de compilación ni credenciales. Comprueba en GitHub que se conservan los commits del LAB01 y el código actualizado.

### Reto de transferencia — Interfaz de un catálogo de biblioteca

Diseña en una copia independiente una pantalla de exploración de libros que reutilice el concepto de un selector genérico.

- Utiliza un tema propio de Material 3 y una estructura desplazable.
- Incluye selectores de categoría, idioma y año; decide cuál es opcional.
- Utiliza un componente reutilizable que reciba las opciones y comunique su selección.
- Habilita la acción de búsqueda solo cuando los campos obligatorios tengan valor.
- Muestra un mensaje de demostración y permite restablecer todos los campos.
- Prueba la selección parcial, la selección completa, la limpieza y una pantalla pequeña.

No necesitas obtener libros desde una API. Explica qué partes del componente de AgroDiversa pudiste reutilizar y qué reglas pertenecen exclusivamente al nuevo problema.

## Lista de comprobación final

- [ ] Se conservó el proyecto móvil del LAB01.
- [ ] La aplicación utiliza Material 3 y el tema de AgroDiversa.
- [ ] Los componentes de Flutter están localizados en español de Colombia.
- [ ] Los cuatro selectores utilizan el mismo componente reutilizable.
- [ ] Los códigos de territorio se conservan como texto.
- [ ] Las opciones se identifican como demostración y no como registros oficiales.
- [ ] La búsqueda requiere departamento, municipio y año, pero no cultivo.
- [ ] El botón de búsqueda muestra únicamente una confirmación de demostración.
- [ ] Limpiar filtros restaura tanto los campos visuales como el estado de la pantalla.
- [ ] La interfaz se puede recorrer en una pantalla pequeña.
- [ ] Las pruebas y el análisis se ejecutaron correctamente.
- [ ] El README y los commits del repositorio individual reflejan el avance.

## Entregables

De acuerdo con las [indicaciones generales de la ruta](../../README.md), entrega:

1. **Enlace al repositorio individual acumulativo:** código actualizado de la aplicación, componente reutilizable, pruebas, README y commits significativos que permitan distinguir los cambios del LAB01 y LAB02.
2. **Informe PDF adjunto:** describe la estructura de la pantalla, las decisiones de diseño, el uso del estado local, los casos de prueba y los cambios conservados en GitHub. Incluye evidencias representativas de la pantalla inicial, las selecciones y su limpieza; responde las cinco preguntas de análisis. No es necesario reproducir todo el código ni adjuntar una captura por cada comando.

El informe se prepara después de las 4,5 horas de trabajo práctico.

## Preguntas de análisis (evaluables)

1. ¿Cómo se relacionan `ThemeData`, Material 3 y `BuildContext`? Explica qué cambiarías para modificar la apariencia general sin editar cada widget y qué trabajo adicional requiere la localización.
2. ¿Por qué elegiste `ListView` para la pantalla y `Row`, `Column` y `Expanded` para organizar contenido interno? Describe un desbordamiento observado y cómo lo corregiste.
3. ¿Por qué el selector reutilizable recibe un mapa y un callback en lugar de conocer directamente los departamentos o municipios? Explica la diferencia entre la etiqueta visible y el identificador.
4. ¿Qué diferencia existe entre el estado del campo, el estado de la pantalla y la condición derivada que habilita la búsqueda? Explica cómo `setState` y el reinicio del formulario mantienen coherentes esos elementos.
5. ¿Qué comprueban tus pruebas sobre selección parcial, cultivo opcional, limpieza y pantalla pequeña? Explica por qué la demostración no permite afirmar que existen registros reales para las opciones elegidas.

## Referencias oficiales

- [Introducción a los widgets](https://docs.flutter.dev/ui/widgets-intro)
- [Temas en Flutter](https://docs.flutter.dev/cookbook/design/themes)
- [Localización e internacionalización](https://docs.flutter.dev/ui/internationalization)
- [Layouts en Flutter](https://docs.flutter.dev/ui/layout)
- [Restricciones de tamaño](https://docs.flutter.dev/ui/layout/constraints)
- [Gestión del estado local](https://docs.flutter.dev/data-and-backend/state-mgmt/ephemeral-vs-app)
- [State.setState](https://api.flutter.dev/flutter/widgets/State/setState.html)
- [DropdownButtonFormField](https://api.flutter.dev/flutter/material/DropdownButtonFormField-class.html)
- [FormState.reset](https://api.flutter.dev/flutter/widgets/FormState/reset.html)
- [Mostrar mensajes con SnackBar](https://docs.flutter.dev/cookbook/design/snackbars)
- [Introducción a las pruebas de widgets](https://docs.flutter.dev/cookbook/testing/widget/introduction)
- [Desplazamiento en pruebas](https://docs.flutter.dev/cookbook/testing/widget/scrolling)
- [Flutter Inspector](https://docs.flutter.dev/tools/devtools/inspector)
- [Repositorio de referencia de AgroDiversa](https://github.com/ethan-fullstack/agrodiversa)

## Siguiente laboratorio

En el Laboratorio 03 de AgroDiversa aprenderás a representar observaciones agrícolas con modelos de dominio tipados y a transformar registros JSON mediante un DTO. Mantendrás la interfaz y sustituirás progresivamente los datos ilustrativos por estructuras que respeten el contrato de la fuente. La conexión real con la API se abordará más adelante.
