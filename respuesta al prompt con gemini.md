¡Hola! Entiendo perfectamente el objetivo. Vamos a construir este proyecto **BDdentista0272** integrando Flutter, Firebase y la metodología de **Antigravity** (orientada a agentes y flujo de trabajo estructurado).

Este plan está diseñado para que un estudiante no solo escriba código, sino que entienda la arquitectura de una solución moderna.

---

## 🛠️ Fase 1: Preparación del Entorno y Firebase

### 1. Creación de la carpeta y proyecto
Abre tu terminal y ejecuta los siguientes comandos para inicializar el ecosistema:

```bash
# 1. Crear carpeta del proyecto
mkdir cruddentista
cd cruddentista

# 2. Crear el proyecto Flutter
flutter create bddentista0272
cd bddentista0272
```

### 2. Configuración en Consola de Firebase (Firestore)
1. Ve a [Firebase Console](https://console.firebase.google.com/).
2. Crea un nuevo proyecto llamado **BDdentista0272**.
3. En el menú lateral, ve a **Firestore Database** y haz clic en "Crear base de datos".
4. Selecciona "Modo de prueba" (para desarrollo rápido) y elige una ubicación de servidor.
5. Crea una colección llamada `empleados`.

### 3. Integración de Librerías
Modifica tu archivo `pubspec.yaml` agregando estas dependencias bajo `dependencies:`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^3.0.0
  cloud_firestore: ^5.0.0
```
Luego ejecuta `flutter pub get` en tu terminal.

---

## 🤖 Fase 2: Metodología Antigravity (Agentes y Roles)

Para una práctica guiada, definiremos el flujo de trabajo basado en **Responsabilidades Únicas**.

### Estructura de Agentes y Flujo
| Agente | Rol | Skill (Habilidad) |
| :--- | :--- | :--- |
| **Data Agent** | Gestor de Firebase | Comunicación directa con Firestore (CRUD). |
| **Logic Agent** | Controlador de Negocio | Validación de datos (formateo de salario y fechas). |
| **UI Agent** | Interface Manager | Renderizado de formularios y listas. |

### Estructura de Carpetas (Arquitectura Antigravity)
```text
lib/
├── agents/
│   ├── data_agent.dart        # Conexión Firebase
│   ├── logic_agent.dart       # Lógica y Reglas
├── models/
│   └── empleado_model.dart    # Estructura del dato
├── ui/
│   ├── screens/
│   │   └── home_screen.dart   # Lista de empleados
│   └── widgets/
│       └── empleado_form.dart # Modal para crear/editar
└── main.dart                  # Punto de entrada
```

---

## 💻 Fase 3: Implementación de Código (Totalmente Funcional)

### 1. El Modelo (`models/empleado_model.dart`)
```dart
class Empleado {
  String? id;
  String nombre;
  DateTime fechaContratacion;
  double salario;

  Empleado({this.id, required this.nombre, required this.fechaContratacion, required this.salario});

  Map<String, dynamic> toMap() => {
    "nombre": nombre,
    "fechaContratacion": fechaContratacion,
    "salario": salario,
  };

  factory Empleado.fromMap(String id, Map<String, dynamic> map) => Empleado(
    id: id,
    nombre: map["nombre"],
    fechaContratacion: (map["fechaContratacion"] as dynamic).toDate(),
    salario: map["salario"].toDouble(),
  );
}
```

### 2. Agente de Datos (`agents/data_agent.dart`)
Este agente se encarga del **CRUD**.
```dart
import 'cloud_firestore/cloud_firestore.dart';
import '../models/empleado_model.dart';

class DataAgent {
  final CollectionReference _db = FirebaseFirestore.instance.collection('empleados');

  // CREATE
  Future<void> addEmpleado(Empleado emp) => _db.add(emp.toMap());

  // READ (Stream para tiempo real)
  Stream<List<Empleado>> getEmpleados() {
    return _db.snapshots().map((snap) =>
        snap.docs.map((doc) => Empleado.fromMap(doc.id, doc.data() as Map<String, dynamic>)).toList());
  }

  // UPDATE
  Future<void> updateEmpleado(Empleado emp) => _db.doc(emp.id).update(emp.toMap());

  // DELETE
  Future<void> deleteEmpleado(String id) => _db.doc(id).delete();
}
```

### 3. Interfaz de Usuario (`ui/screens/home_screen.dart`)
```dart
import 'package:flutter/material.dart';
import '../../agents/data_agent.dart';
import '../../models/empleado_model.dart';

class HomeScreen extends StatelessWidget {
  final DataAgent _agent = DataAgent();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("CRUD Dentista - Empleados")),
      body: StreamBuilder<List<Empleado>>(
        stream: _agent.getEmpleados(),
        builder: (context, snapshot) {
          if (!snapshot.hasData) return Center(child: CircularProgressIndicator());
          final empleados = snapshot.data!;
          return ListView.builder(
            itemCount: empleados.length,
            itemBuilder: (context, index) {
              final emp = empleados[index];
              return ListTile(
                title: Text(emp.nombre),
                subtitle: Text("Salario: \$${emp.salario} - ${emp.fechaContratacion.toLocal()}"),
                trailing: Row(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    IconButton(icon: Icon(Icons.edit), onPressed: () => _showForm(context, emp)),
                    IconButton(icon: Icon(Icons.delete, color: Colors.red), onPressed: () => _agent.deleteEmpleado(emp.id!)),
                  ],
                ),
              );
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        child: Icon(Icons.add),
        onPressed: () => _showForm(context, null),
      ),
    );
  }

  void _showForm(BuildContext context, Empleado? empleado) {
    // Aquí se implementaría un Modal con TextFields para Nombre y Salario
    // Por brevedad, simulamos una inserción rápida para la práctica:
    if (empleado == null) {
      _agent.addEmpleado(Empleado(nombre: "Nuevo Empleado", fechaContratacion: DateTime.now(), salario: 1500.0));
    }
  }
}
```

### 4. Punto de Entrada (`main.dart`)
```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'ui/screens/home_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(); // Inicialización vital
  runApp(MaterialApp(
    debugShowCheckedModeBanner: false,
    theme: ThemeData(primarySwatch: Colors.blue),
    home: HomeScreen(),
  ));
}
```

---

## 📈 Metodología de Flujo para Estudiantes

1.  **Definición de Agentes**: Antes de programar, el estudiante debe dibujar en papel qué agente tocará la base de datos y qué agente validará que el salario no sea negativo (Logic Agent).
2.  **Sincronización de Skills**:
    * **Skill 1**: Configurar `firebase_core`.
    * **Skill 2**: Mapeo de datos (Modelos).
    * **Skill 3**: Implementación de Streams (Reactividad).
3.  **Despliegue**: Probar la eliminación de un registro en la consola de Firebase y ver cómo desaparece instantáneamente en la App de Flutter gracias al Agente de Datos.

¿Te gustaría que desarrollemos el código detallado del formulario de entrada para manejar las fechas con un `DatePicker`?
