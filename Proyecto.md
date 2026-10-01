# Proyecto

Esta página describe el diseño del sistema: los diagramas de flujo, el diagrama de clases y la explicación de cada clase con su propósito, sus variables y sus métodos.

## Contenido

1. [Diagramas de flujo](#1-diagramas-de-flujo)
2. [Diagrama de clases](#2-diagrama-de-clases)
3. [Estructura de paquetes](#3-estructura-de-paquetes)
4. [Descripción de las clases](#4-descripción-de-las-clases)

---

## 1. Diagramas de flujo

### 1.1 Flujo general del sistema

Muestra la carga inicial de la información (con la regeneración de archivos faltantes), el control de acceso con un máximo de tres intentos y el menú principal con sus cinco opciones.

![Diagrama de flujo general](imagenes/flujo_general.png)

### 1.2 Flujo de creación de citas

Detalla las validaciones al crear una cita: ID único, fecha válida y futura, doctor y paciente existentes y disponibilidad del horario.

![Diagrama de flujo de creación de citas](imagenes/flujo_citas.png)

### 1.3 Diagramas de la entrega uno (avance)

Los diagramas de flujo elaborados en el avance de la evidencia, junto con el pseudocódigo en PSeInt, se conservan en el repositorio:

- Diagramas del avance: [`Diagramas/PNG`](https://github.com/AL07075185/sistema-citas-clinica/tree/master/Diagramas/PNG)
- Pseudocódigo: [`Pseint/Sistema_Clinica_final.psc`](https://github.com/AL07075185/sistema-citas-clinica/blob/master/Pseint/Sistema_Clinica_final.psc)

Durante la implementación el flujo se mejoró en estos puntos:

| Punto | Avance | Versión final |
|---|---|---|
| Carga inicial | Arreglos vacíos | Carga de CSV y regeneración de archivos faltantes |
| Inicio de sesión | Intentos ilimitados | Máximo tres intentos |
| Menú principal | Cuatro opciones | Cinco opciones (se agrega Administradores) |
| Fecha de la cita | Texto libre | Formato validado y fecha futura |
| Disponibilidad | No se verificaba | Sin empalmes de doctor o paciente |
| Almacenamiento | Arreglos en memoria | Guardado inmediato en archivos CSV |

---

## 2. Diagrama de clases

### 2.1 Clases principales

Relación entre el sistema, los gestores y las entidades. Se aprecian la **herencia** (`Doctor` y `Paciente` de `Persona`), la **implementación** de la interfaz `Persistible<T>`, la **composición** de los gestores dentro de `SistemaClinica` y la **asociación** de `Cita` con un doctor y un paciente.

![Diagrama de clases principal](imagenes/clases_principal.png)

### 2.2 Clases de apoyo

Clases que centralizan la entrada de datos, el manejo de archivos y los errores de validación.

![Diagrama de clases de apoyo](imagenes/clases_apoyo.png)

### 2.3 Relaciones

| Relación | Tipo | Descripción |
|---|---|---|
| `Main` → `SistemaClinica` | Dependencia | `Main` crea e inicia el sistema |
| `SistemaClinica` ◆ gestores | Composición | El sistema crea y contiene un gestor por entidad |
| `SistemaClinica` ◇ `Administrador` | Agregación | El sistema mantiene la lista de administradores |
| `SistemaClinica` → `Consola` | Asociación | Toda la interacción con el usuario pasa por `Consola` |
| `Doctor`, `Paciente` → `Persona` | Herencia | Reutilizan id y nombre de la clase abstracta |
| Gestores → `Persistible<T>` | Implementación | Cada gestor define cómo guardar y cargar sus datos |
| Gestores ◇ entidades | Agregación | Cada gestor administra una lista de su entidad |
| `Cita` → `Doctor`, `Paciente` | Asociación | Cada cita tiene exactamente un doctor y un paciente |
| `GestorCitas` → `GestorDoctores`, `GestorPacientes` | Asociación | Al cargar citas busca al doctor y al paciente por ID |
| Gestores → `ArchivoCsv` | Dependencia | Leen y escriben sus archivos CSV |
| Gestores → `ValidacionException` | Dependencia | Lanzan la excepción cuando un dato no es válido |

---

## 3. Estructura de paquetes

```
src/main/java/mx/clinica
├── Main.java
├── SistemaClinica.java
├── modelo/          Persona, Doctor, Paciente, Cita, Administrador
├── gestores/        GestorDoctores, GestorPacientes, GestorCitas
├── persistencia/    Persistible, ArchivoCsv
└── util/            Consola, ValidacionException
```

| Paquete | Responsabilidad |
|---|---|
| `mx.clinica` | Punto de entrada, control de acceso y menús |
| `mx.clinica.modelo` | Entidades que representan los datos del consultorio |
| `mx.clinica.gestores` | Registro, búsqueda, validación y persistencia de cada entidad |
| `mx.clinica.persistencia` | Contrato y utilidades para los archivos CSV |
| `mx.clinica.util` | Entrada de datos validada, pantalla y excepciones propias |

---

## 4. Descripción de las clases

### `Main`
**Paquete:** `mx.clinica` · **Tipo:** clase concreta

**Propósito:** punto de entrada del programa. Configura la salida con la codificación de la consola, crea `SistemaClinica`, lo inicializa, ejecuta el inicio de sesión y el menú principal, y guarda la información si la entrada de datos termina inesperadamente.

| Método | Descripción |
|---|---|
| `main(String[] args)` | Inicia el sistema y atiende `IOException` (carpeta `db` inaccesible) y `EntradaFinalizadaException` |

---

### `SistemaClinica`
**Paquete:** `mx.clinica` · **Tipo:** clase concreta

**Propósito:** coordina el sistema. Contiene los gestores, la lista de administradores y la consola; controla el acceso y muestra todos los menús. Equivale al algoritmo principal y a los subprocesos de menú del pseudocódigo.

| Variable | Tipo | Descripción |
|---|---|---|
| `ARCHIVO_ADMINS` | `static final String` | Ruta `db/administradores.csv` |
| `ENCABEZADO_ADMINS` | `static final String` | Encabezado del CSV de administradores |
| `MAX_INTENTOS_LOGIN` | `static final int` | Número máximo de intentos de inicio de sesión (3) |
| `gestorDoctores` | `GestorDoctores` | Gestor de doctores |
| `gestorPacientes` | `GestorPacientes` | Gestor de pacientes |
| `gestorCitas` | `GestorCitas` | Gestor de citas |
| `administradores` | `List<Administrador>` | Usuarios con acceso al sistema |
| `consola` | `Consola` | Entrada y salida de datos |
| `autenticado` | `boolean` | Indica si hay una sesión iniciada |
| `adminActual` | `String` | ID del administrador que inició sesión |

| Método | Descripción |
|---|---|
| `inicializar()` | Valida la carpeta `db` y carga administradores, doctores, pacientes y citas |
| `getGestores()` | Devuelve los tres gestores como `List<Persistible<?>>` (polimorfismo) |
| `guardarTodo()` | Guarda toda la información del sistema |
| `guardarGestor(Persistible<?>)` | Guarda un gestor; si falla muestra el error y devuelve `false` |
| `cargarAdministradores()` | Lee los administradores; si no hay, crea `admin / 1234` |
| `guardarAdministradores()` | Escribe `administradores.csv` |
| `autenticar(String, String)` | Verifica las credenciales contra la lista de administradores |
| `login()` | Pantalla de inicio de sesión con máximo de tres intentos |
| `isAutenticado()` | Indica si hay una sesión activa |
| `mostrarMenu()` | Menú principal; atrapa errores inesperados para que el programa continúe |
| `leerOpcionSubmenu(String, String, String)` | Muestra un submenú estándar (listar / registrar / regresar) |
| `menuDoctores()`, `listarDoctores()`, `registrarDoctores()` | Módulo de doctores |
| `menuPacientes()`, `listarPacientes()`, `registrarPacientes()` | Módulo de pacientes |
| `menuCitas()`, `listarCitas()`, `crearCitas()` | Módulo de citas |
| `leerFechaFutura()` | Pide la fecha hasta que sea válida y futura |
| `seleccionarDoctor()`, `seleccionarPaciente()` | Piden el ID hasta encontrarlo; Enter vacío cancela |
| `menuAdministradores()`, `registrarAdministrador()`, `existeAdministrador(String)` | Módulo de administradores |
| `leerIdNuevo(String, VerificadorId)` | Pide un ID no vacío, sin comas y no repetido (reutilizado por los cuatro módulos) |

**Interfaz interna `VerificadorId`:** interfaz funcional con el método `existe(String id)`; permite pasar referencias a métodos como `gestorDoctores::existeId`.

---

### `Persona`
**Paquete:** `mx.clinica.modelo` · **Tipo:** clase abstracta

**Propósito:** concentra los atributos comunes de doctores y pacientes, evitando duplicar código.

| Variable | Tipo | Descripción |
|---|---|---|
| `id` | `String` | Identificador único |
| `nombre` | `String` | Nombre completo |

| Método | Descripción |
|---|---|
| `getId()`, `setId(String)` | Acceso al identificador |
| `getNombre()`, `setNombre(String)` | Acceso al nombre |
| `getTipo()` | **Abstracto.** Devuelve el tipo de persona |
| `aCamposCsv()` | **Abstracto.** Devuelve los campos que se guardan en el CSV |
| `toString()` | Devuelve `ID \| Nombre` |

---

### `Doctor`
**Paquete:** `mx.clinica.modelo` · **Tipo:** clase concreta, hereda de `Persona`

**Propósito:** representa a un doctor del consultorio.

| Variable | Tipo | Descripción |
|---|---|---|
| `especialidad` | `String` | Especialidad médica |

| Método | Descripción |
|---|---|
| `getEspecialidad()`, `setEspecialidad(String)` | Acceso a la especialidad |
| `getTipo()` | Devuelve `"Doctor"` |
| `aCamposCsv()` | Devuelve `id, nombre, especialidad` |
| `toString()` | Devuelve `ID \| Nombre \| Especialidad` |

---

### `Paciente`
**Paquete:** `mx.clinica.modelo` · **Tipo:** clase concreta, hereda de `Persona`

**Propósito:** representa a una persona que acude al consultorio. No agrega atributos; implementa los métodos abstractos de `Persona`.

| Método | Descripción |
|---|---|
| `getTipo()` | Devuelve `"Paciente"` |
| `aCamposCsv()` | Devuelve `id, nombre` |

---

### `Cita`
**Paquete:** `mx.clinica.modelo` · **Tipo:** clase concreta

**Propósito:** relaciona a un doctor y un paciente en una fecha y hora con un motivo.

| Variable | Tipo | Descripción |
|---|---|---|
| `FORMATO_FECHA` | `static final DateTimeFormatter` | Formato `dd/MM/uuuu HH:mm` en modo estricto (rechaza fechas como 31/02) |
| `id` | `String` | Identificador único |
| `fechaHora` | `LocalDateTime` | Fecha y hora de la cita |
| `motivo` | `String` | Motivo de la consulta |
| `doctor` | `Doctor` | Doctor que atiende |
| `paciente` | `Paciente` | Paciente que asiste |

| Método | Descripción |
|---|---|
| Métodos `get` y `set` | Acceso a cada atributo |
| `getFechaHoraTexto()` | Devuelve la fecha con el formato `DD/MM/AAAA HH:MM` |
| `aCamposCsv()` | Devuelve `id, fechaHora, motivo, idDoctor, idPaciente` |
| `toString()` | Devuelve la cita con los nombres del doctor y del paciente |

---

### `Administrador`
**Paquete:** `mx.clinica.modelo` · **Tipo:** clase concreta

**Propósito:** almacena las credenciales de un usuario con acceso al sistema.

| Variable | Tipo | Descripción |
|---|---|---|
| `id` | `String` | Usuario |
| `contrasena` | `String` | Contraseña |

| Método | Descripción |
|---|---|
| `getId()`, `getContrasena()` | Acceso a las credenciales |
| `autenticar(String, String)` | Devuelve `true` si el ID y la contraseña coinciden |
| `aCamposCsv()` | Devuelve `id, contrasena` |

---

### `Persistible<T>`
**Paquete:** `mx.clinica.persistencia` · **Tipo:** interfaz genérica

**Propósito:** define las operaciones de guardado y carga que implementan los gestores; permite tratarlos de forma uniforme.

| Método | Descripción |
|---|---|
| `guardar(String ruta)` | Guarda la colección completa en el archivo |
| `cargar(String ruta)` | Carga la colección desde el archivo y la devuelve |
| `getRutaArchivo()` | Devuelve la ruta del archivo CSV del gestor |

---

### `ArchivoCsv`
**Paquete:** `mx.clinica.persistencia` · **Tipo:** clase de utilidades (métodos estáticos, constructor privado)

**Propósito:** centraliza la lectura y escritura de archivos CSV en UTF-8 y la validación de la carpeta `db`.

| Variable | Tipo | Descripción |
|---|---|---|
| `CARPETA_DB` | `static final String` | Nombre de la carpeta de datos (`db`) |

| Método | Descripción |
|---|---|
| `rutaEnDb(String)` | Construye la ruta de un archivo dentro de `db` |
| `asegurarCarpetaDb()` | Crea la carpeta `db` y su `.gitignore` si no existen |
| `asegurarArchivo(String, String)` | Crea el archivo con su encabezado si no existe |
| `respaldar(String)` | Copia el archivo a `.respaldo` cuando tiene líneas inválidas |
| `leer(String)` | Lee las filas de datos (sin encabezado) usando `try-with-resources` |
| `escribir(String, String, List<String[]>)` | Escribe en un archivo temporal y lo reemplaza para no perder datos |
| `unirCampos(String[])` | Une campos en una línea CSV, entrecomillando los que tienen comas o comillas |
| `separarLinea(String)` | Separa una línea CSV respetando los campos entre comillas |

---

### `GestorDoctores` / `GestorPacientes`
**Paquete:** `mx.clinica.gestores` · **Tipo:** clases concretas, implementan `Persistible<Doctor>` y `Persistible<Paciente>`

**Propósito:** administran el registro, la búsqueda y la persistencia de doctores (`db/doctores.csv`) y pacientes (`db/pacientes.csv`). Ambas tienen la misma estructura.

| Variable | Tipo | Descripción |
|---|---|---|
| `ENCABEZADO` | `static final String` | Encabezado del archivo CSV |
| `doctores` / `pacientes` | `List<Doctor>` / `List<Paciente>` | Colección en memoria |
| `rutaArchivo` | `String` | Ruta del archivo CSV |

| Método | Descripción |
|---|---|
| `agregarDoctor(Doctor)` / `agregarPaciente(Paciente)` | Agrega validando ID no vacío ni repetido; lanza `ValidacionException` |
| `listarDoctores()` / `listarPacientes()` | Devuelve la lista como no modificable |
| `buscarPorId(String)` | Busca por ID sin distinguir mayúsculas; devuelve `null` si no existe |
| `existeId(String)` | Indica si el ID ya está registrado |
| `guardar(String)` | Escribe la colección en el CSV |
| `cargar(String)` | Regenera el archivo si falta, carga cada fila validándola, avisa de líneas inválidas y las respalda |
| `getRutaArchivo()` | Devuelve la ruta del CSV |

---

### `GestorCitas`
**Paquete:** `mx.clinica.gestores` · **Tipo:** clase concreta, implementa `Persistible<Cita>`

**Propósito:** administra las citas (`db/citas.csv`) y valida la disponibilidad de horarios.

| Variable | Tipo | Descripción |
|---|---|---|
| `ENCABEZADO` | `static final String` | Encabezado del archivo CSV |
| `citas` | `List<Cita>` | Colección en memoria |
| `rutaArchivo` | `String` | Ruta del archivo CSV |
| `gestorDoctores` | `GestorDoctores` | Para relacionar cada cita con su doctor |
| `gestorPacientes` | `GestorPacientes` | Para relacionar cada cita con su paciente |

| Método | Descripción |
|---|---|
| `agregarCita(Cita)` | Valida ID único, doctor y paciente presentes, y que ninguno tenga otra cita a la misma hora |
| `listarCitas()` | Devuelve las citas ordenadas por fecha y hora |
| `buscarPorId(String)`, `existeId(String)` | Búsqueda por ID |
| `guardar(String)` | Escribe las citas guardando los ID de doctor y paciente |
| `cargar(String)` | Convierte la fecha, busca doctor y paciente por ID y atiende `DateTimeParseException` y `ValidacionException` |
| `getRutaArchivo()` | Devuelve la ruta del CSV |

---

### `Consola`
**Paquete:** `mx.clinica.util` · **Tipo:** clase concreta

**Propósito:** centraliza la lectura del teclado con validación, la limpieza de pantalla y la lectura de contraseñas, funcionando igual en CMD, PowerShell, terminales Linux/macOS y la consola de NetBeans.

| Variable | Tipo | Descripción |
|---|---|---|
| `LINEAS_LIMPIAR` | `static final int` | Líneas en blanco para "limpiar" la consola del IDE (40) |
| `scanner` | `Scanner` | Lector del teclado con la codificación de la consola |

| Método | Descripción |
|---|---|
| `codificacionConsola()` | Detecta la codificación de la consola para leer y mostrar acentos y ñ |
| `leerTexto(String)` | Lee una línea sin espacios al inicio ni al final |
| `leerTextoObligatorio(String, String)` | Repite la pregunta hasta obtener un texto no vacío |
| `leerEntero(String)` | Convierte a número; atrapa `NumberFormatException` y devuelve -1 |
| `leerFechaHora(String, DateTimeFormatter)` | Repite hasta obtener una fecha válida; atrapa `DateTimeParseException` |
| `confirmar(String)` | Pregunta S/N |
| `leerContrasena(String)` | Oculta la contraseña cuando se ejecuta en una terminal real |
| `pausar()` | Espera a que el usuario presione Enter |
| `limpiarPantalla()` | `cls` en Windows, código ANSI en Linux/macOS, líneas en blanco en el IDE |
| `esTerminal()` | Distingue una terminal real de la consola del IDE |

**Clase interna `EntradaFinalizadaException`:** se lanza cuando ya no hay datos de entrada, para cerrar el programa guardando la información.

---

### `ValidacionException`
**Paquete:** `mx.clinica.util` · **Tipo:** excepción propia, hereda de `Exception`

**Propósito:** representa errores de datos (ID vacío o duplicado, horario ocupado, línea incompleta). Al ser una excepción verificada, obliga a declararla y atenderla.

| Método | Descripción |
|---|---|
| `ValidacionException(String mensaje)` | Crea la excepción con el mensaje que verá el usuario |
