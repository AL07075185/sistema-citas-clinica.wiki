# Acerca de

El **Sistema de Administración de Citas** es una aplicación de consola desarrollada en Java que simula la operación de un consultorio clínico. Permite registrar a los doctores y a los pacientes, programar citas con fecha y hora, relacionar cada cita con un doctor y un paciente, y restringir el acceso al sistema a usuarios administradores que se identifican con un ID y una contraseña.

Toda la información se almacena en archivos de texto plano con formato **CSV** dentro de la carpeta `db`, por lo que se conserva entre una ejecución y otra. Si la carpeta o alguno de los archivos no existe, el programa los regenera automáticamente.

La aplicación es **portable**: se compila como un archivo FAT JAR que se ejecuta en cualquier sistema operativo con Java 11 o superior.

## Funcionalidades

| Funcionalidad | Descripción |
|---|---|
| Alta de doctores | Registro con identificador único, nombre completo y especialidad |
| Alta de pacientes | Registro con identificador único y nombre completo |
| Creación de citas | Identificador único, fecha y hora (`DD/MM/AAAA HH:MM`) y motivo |
| Relación de citas | Cada cita se vincula con un doctor y un paciente existentes |
| Control de acceso | Inicio de sesión de administradores con un máximo de tres intentos |
| Gestión de administradores | Alta de nuevos usuarios con acceso al sistema |
| Persistencia | Archivos CSV en la carpeta `db`, regenerados si faltan |

## Validaciones

- Los identificadores no pueden estar vacíos, contener comas ni repetirse.
- Las fechas deben tener un formato válido, existir en el calendario y ser futuras.
- Un doctor o un paciente no pueden tener dos citas en la misma fecha y hora.
- No es posible crear citas si no hay doctores y pacientes registrados.
- Si el usuario escribe un dato inválido, el programa muestra el error y continúa ejecutándose.

## Tecnologías

| Tecnología | Uso |
|---|---|
| Java 11+ | Lenguaje de programación |
| Apache NetBeans | Entorno de desarrollo |
| Apache Maven | Compilación y generación del FAT JAR (`maven-shade-plugin`) |
| Git y GitHub | Control de versiones con ramas por funcionalidad |
| CSV (UTF-8) | Almacenamiento de la información |

## Conceptos de programación aplicados

- **Herencia:** `Doctor` y `Paciente` heredan de la clase abstracta `Persona`.
- **Polimorfismo:** los tres gestores se cargan y se guardan mediante la interfaz `Persistible<T>`.
- **Encapsulamiento:** atributos privados con métodos de acceso.
- **Abstracción e interfaces:** clase abstracta `Persona`, interfaz `Persistible<T>`.
- **Manejo de excepciones:** excepción propia `ValidacionException` y bloques `try-catch` en toda la entrada de datos.
- **Manejo de recursos:** archivos abiertos con `try-with-resources`.

## Créditos

Desarrollado por **AL07075185** (matrícula AL07075185) para la evidencia final del curso Computación en Java de la Universidad Tecmilenio. Se distribuye bajo la licencia MIT.
