# Guías

Pasos para configurar el entorno, ejecutar el programa y crear el archivo JAR ejecutable a partir del código del repositorio.

## Contenido

1. [Requisitos](#1-requisitos)
2. [Configuración](#2-configuración)
3. [Ejecución del programa](#3-ejecución-del-programa)
4. [Crear el JAR ejecutable](#4-crear-el-jar-ejecutable)
5. [Solución de problemas](#5-solución-de-problemas)

---

## 1. Requisitos

| Herramienta | Versión | Para qué se usa |
|---|---|---|
| JDK | 11 o superior | Compilar y ejecutar |
| Git | Cualquiera reciente | Descargar el repositorio |
| Apache NetBeans | Reciente (incluye Maven) | Abrir, ejecutar y compilar el proyecto (opcional) |
| Apache Maven | 3.6 o superior | Compilar sin NetBeans (opcional) |

Verifica la instalación de Java:

```bash
java -version
```

---

## 2. Configuración

### 2.1 Descargar el código

Por HTTPS:

```bash
git clone https://github.com/AL07075185/sistema-citas-clinica.git
```

O por SSH:

```bash
git clone git@github.com:AL07075185/sistema-citas-clinica.git
```

La rama `master` contiene la versión estable (`v1.0`). Para ver el desarrollo, cambia a `develop` o a cualquier rama de funcionalidad:

```bash
git checkout develop
```

### 2.2 Abrir en NetBeans

1. Abre NetBeans y selecciona **File > Open Project**.
2. Elige la carpeta `sistema-citas-clinica`. NetBeans la reconoce como proyecto Maven por el archivo `pom.xml`.
3. La primera vez, Maven descarga sus complementos; espera a que termine.

### 2.3 Acentos en la consola de NetBeans

Para que la ventana Output muestre correctamente los acentos y la ñ:

1. Clic derecho sobre el proyecto > **Properties > Run**.
2. En **VM Options** agrega:

```
-Dfile.encoding=UTF-8 -Dstdout.encoding=UTF-8 -Dsun.stdout.encoding=UTF-8
```

> Esta configuración solo aplica dentro de NetBeans y no se guarda en el repositorio. Al ejecutar el JAR desde una terminal no es necesaria: el programa detecta la codificación de la consola.

---

## 3. Ejecución del programa

### 3.1 Desde NetBeans

Presiona **Run Project (F6)**. El programa se ejecuta en la ventana Output, donde también se escriben los datos.

### 3.2 Desde la terminal

```bash
java -jar target/SistemaCitasClinica.jar
```

> La carpeta `db` se crea en el directorio desde el que se ejecuta el comando.

### 3.3 Primera ejecución

Si no existen los archivos de datos, el programa los crea y genera el administrador por defecto:

```
[INFO] Archivo de administradores regenerado. Administrador por defecto: admin / 1234
[INFO] Archivo db/doctores.csv no encontrado: se regeneró vacío.
[INFO] Archivo db/pacientes.csv no encontrado: se regeneró vacío.
[INFO] Archivo db/citas.csv no encontrado: se regeneró vacío.
[INFO] Datos cargados: 0 doctores, 0 pacientes, 0 citas.
```

| Usuario | Contraseña |
|---|---|
| `admin` | `1234` |

### 3.4 Uso del menú

```
~~~ Menú Principal ~~~ (usuario: admin)
1. Gestionar doctores
2. Gestionar pacientes
3. Gestionar citas
4. Gestionar administradores
5. Salir
```

Orden recomendado para la primera prueba:

1. **Gestionar doctores > Registrar doctor:** captura ID, nombre y especialidad.
2. **Gestionar pacientes > Registrar paciente:** captura ID y nombre.
3. **Gestionar citas > Crear cita:** captura ID, fecha y hora (`15/10/2026 09:30`), motivo, y elige el doctor y el paciente por su ID. Presiona Enter sin escribir para cancelar la selección.
4. **Gestionar citas > Listar citas:** las citas aparecen ordenadas por fecha.
5. **Salir:** guarda la información y cierra el programa.

### 3.5 Archivos de datos

| Archivo | Columnas |
|---|---|
| `db/doctores.csv` | `id,nombre,especialidad` |
| `db/pacientes.csv` | `id,nombre` |
| `db/citas.csv` | `id,fechaHora,motivo,idDoctor,idPaciente` |
| `db/administradores.csv` | `id,contrasena` |

Estos archivos no se suben al repositorio (los excluye `db/.gitignore`). Si se borra alguno, el programa lo regenera en la siguiente ejecución.

---

## 4. Crear el JAR ejecutable

El proyecto está configurado con `maven-shade-plugin` para generar un **FAT JAR**: un solo archivo con todas las clases y dependencias, listo para ejecutarse en cualquier sistema con Java.

### 4.1 Con NetBeans

1. Clic derecho sobre el proyecto > **Clean and Build** (`Shift + F11`).
2. Espera el mensaje `BUILD SUCCESS` en la ventana Output.
3. El archivo queda en:

```
target/SistemaCitasClinica.jar
```

> En `target` también aparece `original-SistemaCitasClinica.jar`; es una copia intermedia que no se utiliza.

### 4.2 Con Maven desde la terminal

```bash
cd sistema-citas-clinica
mvn clean package
java -jar target/SistemaCitasClinica.jar
```

### 4.3 Solo con el JDK (sin Maven)

Linux / macOS:

```bash
javac --release 11 -encoding UTF-8 -d build/classes $(find src -name "*.java")
jar cfe SistemaCitasClinica.jar mx.clinica.Main -C build/classes .
java -jar SistemaCitasClinica.jar
```

Windows (CMD):

```bat
dir /s /b src\main\java\*.java > fuentes.txt
javac --release 11 -encoding UTF-8 -d build\classes @fuentes.txt
jar cfe SistemaCitasClinica.jar mx.clinica.Main -C build\classes .
java -jar SistemaCitasClinica.jar
```

### 4.4 Qué hace cada fase de Maven

| Fase | Acción |
|---|---|
| `clean` | Elimina la carpeta `target` |
| `compile` | Compila los `.java` con el nivel de Java 11 |
| `package` | Empaqueta las clases y genera el FAT JAR con la clase principal `mx.clinica.Main` |

---

## 5. Solución de problemas

| Problema | Solución |
|---|---|
| Los acentos se ven como símbolos en NetBeans | Agrega las VM Options del apartado 2.3 |
| Los acentos se ven mal en CMD | Ejecuta el JAR **sin** opciones `-D...`; el programa detecta la codificación |
| No aparecen los datos capturados | Ejecuta el programa desde la misma carpeta; `db` se crea donde se ejecuta el comando |
| `Error: acceso denegado` | Usa `admin / 1234` o un administrador registrado; hay tres intentos |
| `[AVISO] ... línea N` al iniciar | El archivo tenía datos inválidos; se omiten y se guarda una copia `.respaldo` |
| `java: command not found` | Instala el JDK 11 o superior y agrega `java` al `PATH` |
| `UnsupportedClassVersionError` | La versión de Java instalada es menor a 11 |
