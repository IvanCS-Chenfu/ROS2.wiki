<a id="inicio"></a>

# Workspace y Paquete

> Organización del código ROS 2: workspaces, paquetes, tipos de build, dependencias, `colcon`, `rosdep` y archivos de configuración de paquetes C++ y Python.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Tema | Organización y construcción |
| Herramientas | `colcon`, `ament_cmake`, `ament_python`, `rosdep` |
| Archivos clave | `package.xml`, `CMakeLists.txt`, `setup.py`, `setup.cfg` |
| Repositorio | `paquete_cpp`, `paquete_python`, `interfaces_paquete_python` |

---

## 🧭 Antes de leer esta página

- [Instalación](https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion) — ROS 2 Iron y herramientas de desarrollo.
- [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux) — directorios, rutas y comandos de shell si necesitas profundizar.

---

<a id="indice"></a>

## 📑 Índice

1. [Entornos, underlay y overlay](#1-entornos-underlay-y-overlay)
2. [Workspace](#2-workspace)
   - [2.1. Estructura](#2-1-estructura)
   - [2.2. Crear un workspace](#2-2-crear-workspace)
3. [Construcción con `colcon`](#3-construccion-con-colcon)
   - [3.1. Construir todo](#3-1-build-completo)
   - [3.2. Construir un paquete](#3-2-build-selectivo)
   - [3.3. `--symlink-install`](#3-3-symlink-install)
   - [3.4. Activar el resultado](#3-4-source-overlay)
4. [Paquetes ROS 2](#4-paquetes-ros-2)
   - [4.1. Crear paquete C++](#4-1-crear-paquete-cpp)
   - [4.2. Crear paquete Python](#4-2-crear-paquete-python)
5. [Paquete C++ con `ament_cmake`](#5-paquete-c-con-ament-cmake)
   - [5.1. `package.xml`](#5-1-package-xml)
   - [5.2. `CMakeLists.txt`](#5-2-cmakelists)
   - [5.3. Instalar `launch/` y `config/`](#5-3-recursos-share)
6. [Paquete Python con `ament_python`](#6-paquete-python-con-ament-python)
   - [6.1. `console_scripts`](#6-1-entry-points)
   - [6.2. Instalar launch y configuración](#6-2-data-files)
7. [Dependencias y `rosdep`](#7-dependencias-y-rosdep)
8. [Paquetes de interfaces](#8-paquetes-de-interfaces)
9. [Errores habituales y flujo de trabajo](#9-errores-habituales-y-flujo-de-trabajo)
10. [Organización del repositorio durante la transición](#repositorio-legacy)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    H["Workspace y Paquete"]
    H --> A1["1. Entornos, underlay y overlay"]
    click A1 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#1-entornos-underlay-y-overlay" "Ir a 1"
    H --> A2["2. Workspace"]
    click A2 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#2-workspace" "Ir a 2"
    H --> A3["3. Construcción con `colcon`"]
    click A3 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#3-construccion-con-colcon" "Ir a 3"
    H --> A4["4. Paquetes ROS 2"]
    click A4 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#4-paquetes-ros-2" "Ir a 4"
    H --> A5["5. Paquete C++ con `ament_cmake`"]
    click A5 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#5-paquete-c-con-ament-cmake" "Ir a 5"
    H --> A6["6. Paquete Python con `ament_python`"]
    click A6 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#6-paquete-python-con-ament-python" "Ir a 6"
    H --> A7["7. Dependencias y `rosdep`"]
    click A7 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#7-dependencias-y-rosdep" "Ir a 7"
    H --> A8["8. Paquetes de interfaces"]
    click A8 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#8-paquetes-de-interfaces" "Ir a 8"
    H --> A9["9. Errores habituales y flujo de trabajo"]
    click A9 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#9-errores-habituales-y-flujo-de-trabajo" "Ir a 9"
    H --> A10["10. Organización del repositorio durante la transición"]
    click A10 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#repositorio-legacy" "Ir a 10"
```
---


<a id="1-entornos-underlay-y-overlay"></a>

# 1. Entornos, underlay y overlay

## 📚 Bibliografía y enlaces de interés

- [Creating a workspace](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html) — Conceptos de workspace, underlay y overlay.
- [Configuring ROS 2 environment](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html) — Funcionamiento del `source` de una instalación o workspace.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    S1["1. Entornos, underlay y overlay"]
    S1 --> S1_1["Underlay"]
    S1 --> S1_2["Overlay"]
    S1 --> S1_3["Variables"]
    S1 --> S1_4["Source"]
```
Cuando se ejecuta:

```bash
source /opt/ros/iron/setup.bash
```

se activa el **underlay** de Iron. Un workspace propio construido encima actúa como **overlay**:

```text
/opt/ros/iron       ← underlay: paquetes instalados de Iron
      │
      ▼
~/ros2_tutorial     ← overlay: tus paquetes
      │
      └── install/setup.bash
```

Después de construir el workspace:

```bash
source ~/ros2_tutorial/install/setup.bash
```

El overlay puede localizar sus propios paquetes y también los del underlay.

> [!TIP]
> Para evitar confusión al recompilar, es buena práctica ejecutar `colcon build` desde una terminal que tenga activado el underlay pero **no** un overlay antiguo del mismo workspace.

---


## 📝 Mini resumen del apartado 1

En este apartado se ha desarrollado **Entornos, underlay y overlay**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="2-workspace"></a>

# 2. Workspace

## 📚 Bibliografía y enlaces de interés

- [Creating a workspace — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html) — Tutorial oficial de workspaces.
- [colcon](https://colcon.readthedocs.io/) — Documentación de la herramienta de build.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    S2["2. Workspace"]
    S2 --> S2_1["2.1. Estructura"]
    S2 --> S2_2["2.2. Crear un workspace"]
```
Un workspace es un directorio de trabajo que agrupa uno o más paquetes ROS 2.

<a id="2-1-estructura"></a>

## 2.1. Estructura

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB2_1_1["2.1. Estructura"]
    SUB2_1_1 --> SUB2_1_1_1["src"]
    SUB2_1_1 --> SUB2_1_1_2["build"]
    SUB2_1_1 --> SUB2_1_1_3["install"]
    SUB2_1_1 --> SUB2_1_1_4["log"]
```


Antes de compilar suele existir solo `src/`:

```text
ros2_tutorial/
└── src/
    ├── paquete_cpp/
    ├── paquete_python/
    └── interfaces_paquete_python/
```

Tras `colcon build` aparecen:

```text
ros2_tutorial/
├── src/       # código fuente
├── build/     # archivos intermedios de construcción
├── install/   # resultado instalado y setup del overlay
└── log/       # registros de colcon
```

<a id="2-2-crear-workspace"></a>

## 2.2. Crear un workspace

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB2_2_2["2.2. Crear un workspace"]
    SUB2_2_2 --> SUB2_2_2_1["Directorio"]
    SUB2_2_2 --> SUB2_2_2_2["src"]
    SUB2_2_2 --> SUB2_2_2_3["colcon"]
    SUB2_2_2 --> SUB2_2_2_4["source"]
```


```bash
mkdir -p ~/ros2_tutorial/src
cd ~/ros2_tutorial
```

No hay un comando ROS especial para crear el directorio: lo importante es la convención `src/` y ejecutar `colcon` desde la raíz.

---


## 📝 Mini resumen del apartado 2

En este apartado se ha desarrollado **Workspace**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **2.1. Estructura:** debe poder relacionarse con el objetivo general de **Workspace** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **2.2. Crear un workspace:** debe poder relacionarse con el objetivo general de **Workspace** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="3-construccion-con-colcon"></a>

# 3. Construcción con `colcon`

## 📚 Bibliografía y enlaces de interés

- [colcon tutorial](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html) — Construcción de workspaces ROS 2.
- [colcon build verb](https://colcon.readthedocs.io/en/released/reference/verb/build.html) — Opciones de `colcon build`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    S3["3. Construcción con `colcon`"]
    S3 --> S3_1["3.1. Construir todo"]
    S3 --> S3_2["3.2. Construir un paquete"]
    S3 --> S3_3["3.3. `--symlink-install`"]
    S3 --> S3_4["3.4. Activar el resultado"]
```
<a id="3-1-build-completo"></a>

## 3.1. Construir todo

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB3_1_3["3.1. Construir todo"]
    SUB3_1_3 --> SUB3_1_3_1["colcon build"]
    SUB3_1_3 --> SUB3_1_3_2["build"]
    SUB3_1_3 --> SUB3_1_3_3["install"]
    SUB3_1_3 --> SUB3_1_3_4["source"]
```


```bash
cd ~/ros2_tutorial
colcon build
```

<a id="3-2-build-selectivo"></a>

## 3.2. Construir un paquete

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB3_2_4["3.2. Construir un paquete"]
    SUB3_2_4 --> SUB3_2_4_1["--packages-select"]
    SUB3_2_4 --> SUB3_2_4_2["dependencias"]
    SUB3_2_4 --> SUB3_2_4_3["install"]
    SUB3_2_4 --> SUB3_2_4_4["source"]
```


```bash
colcon build --packages-select paquete_cpp
```

Construir un paquete y sus dependencias:

```bash
colcon build --packages-up-to paquete_cpp
```

<a id="3-3-symlink-install"></a>

## 3.3. `--symlink-install`

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB3_3_5["3.3. `--symlink-install`"]
    SUB3_3_5 --> SUB3_3_5_1["Enlaces simbólicos"]
    SUB3_3_5 --> SUB3_3_5_2["Iteración Python"]
    SUB3_3_5 --> SUB3_3_5_3["Recursos"]
    SUB3_3_5 --> SUB3_3_5_4["Límites"]
```


Durante desarrollo Python o de recursos puede ser útil:

```bash
colcon build --symlink-install
```

Reduce la necesidad de reinstalar algunos archivos editables, aunque **los cambios de CMake, interfaces o dependencias siguen requiriendo reconstrucción**.

<a id="3-4-source-overlay"></a>

## 3.4. Activar el resultado

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB3_4_6["3.4. Activar el resultado"]
    SUB3_4_6 --> SUB3_4_6_1["Qué representa"]
    SUB3_4_6 --> SUB3_4_6_2["Cómo se configura"]
    SUB3_4_6 --> SUB3_4_6_3["Cómo se utiliza"]
    SUB3_4_6 --> SUB3_4_6_4["Cómo se verifica"]
```


```bash
source install/setup.bash
```

> **Idea clave:** `colcon build` crea/actualiza el software en `install/`; `source install/setup.bash` hace que la shell encuentre ese resultado.

---


## 📝 Mini resumen del apartado 3

En este apartado se ha desarrollado **Construcción con `colcon`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **3.1. Construir todo:** debe poder relacionarse con el objetivo general de **Construcción con `colcon`** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **3.2. Construir un paquete:** debe poder relacionarse con el objetivo general de **Construcción con `colcon`** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **3.3. `--symlink-install`:** debe poder relacionarse con el objetivo general de **Construcción con `colcon`** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **3.4. Activar el resultado:** debe poder relacionarse con el objetivo general de **Construcción con `colcon`** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="4-paquetes-ros-2"></a>

# 4. Paquetes ROS 2

## 📚 Bibliografía y enlaces de interés

- [Creating your first ROS 2 package](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html) — Estructura y creación de paquetes.
- [ament](https://design.ros2.org/articles/ament.html) — Sistema de build utilizado por ROS 2.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    S4["4. Paquetes ROS 2"]
    S4 --> S4_1["4.1. Crear paquete C++"]
    S4 --> S4_2["4.2. Crear paquete Python"]
```
Un paquete es la unidad principal de organización y distribución de software en ROS 2. Puede contener nodos, librerías, interfaces, launch files, configuración, tests y otros recursos.

No es correcto pensar que “un paquete es un nodo”: **un paquete puede contener muchos ejecutables o ninguno**.

<a id="4-1-crear-paquete-cpp"></a>

## 4.1. Crear paquete C++

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB4_1_7["4.1. Crear paquete C++"]
    SUB4_1_7 --> SUB4_1_7_1["package.xml"]
    SUB4_1_7 --> SUB4_1_7_2["CMakeLists.txt"]
    SUB4_1_7 --> SUB4_1_7_3["src"]
    SUB4_1_7 --> SUB4_1_7_4["install"]
```


```bash
cd ~/ros2_tutorial/src
ros2 pkg create paquete_cpp --build-type ament_cmake
```

<p align="center">
  <img width="170" alt="Estructura de paquete ament_cmake" src="https://github.com/user-attachments/assets/ce8ab64f-9e42-4385-8f49-5431f83b686a" />
</p>

<a id="4-2-crear-paquete-python"></a>

## 4.2. Crear paquete Python

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB4_2_8["4.2. Crear paquete Python"]
    SUB4_2_8 --> SUB4_2_8_1["package.xml"]
    SUB4_2_8 --> SUB4_2_8_2["setup.py"]
    SUB4_2_8 --> SUB4_2_8_3["módulo"]
    SUB4_2_8 --> SUB4_2_8_4["console_scripts"]
```


```bash
cd ~/ros2_tutorial/src
ros2 pkg create paquete_python --build-type ament_python
```

<p align="center">
  <img width="170" alt="Estructura de paquete ament_python" src="https://github.com/user-attachments/assets/71e63fcb-7e50-4180-b994-93eee858bea6" />
</p>

Ejemplo de los dos tipos dentro de un mismo workspace:

<p align="center">
  <img width="190" alt="Paquetes C++ y Python en un workspace" src="https://github.com/user-attachments/assets/2e6660e2-7903-4150-a55d-6e3d383e4784" />
</p>

---


## 📝 Mini resumen del apartado 4

En este apartado se ha desarrollado **Paquetes ROS 2**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **4.1. Crear paquete C++:** debe poder relacionarse con el objetivo general de **Paquetes ROS 2** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **4.2. Crear paquete Python:** debe poder relacionarse con el objetivo general de **Paquetes ROS 2** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="5-paquete-c-con-ament-cmake"></a>

# 5. Paquete C++ con `ament_cmake`

## 📚 Bibliografía y enlaces de interés

- [ament_cmake user documentation](https://docs.ros.org/en/iron/How-To-Guides/Ament-CMake-Documentation.html) — Configuración de paquetes CMake en ROS 2.
- [package.xml format](https://www.ros.org/reps/rep-0149.html) — Formato de manifiesto de paquete.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    S5["5. Paquete C++ con `ament_cmake`"]
    S5 --> S5_1["5.1. `package.xml`"]
    S5 --> S5_2["5.2. `CMakeLists.txt`"]
    S5 --> S5_3["5.3. Instalar `launch/` y `config/`"]
```
El repositorio utiliza [https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/CMakeLists.txt](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/CMakeLists.txt) y [https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/package.xml).

<a id="5-1-package-xml"></a>

## 5.1. `package.xml`

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB5_1_9["5.1. `package.xml`"]
    SUB5_1_9 --> SUB5_1_9_1["metadatos"]
    SUB5_1_9 --> SUB5_1_9_2["dependencias"]
    SUB5_1_9 --> SUB5_1_9_3["build_type"]
    SUB5_1_9 --> SUB5_1_9_4["export"]
```


Declara metadatos y dependencias del paquete. Ejemplo conceptual:

```xml
<package format="3">
  <name>paquete_cpp</name>
  <version>0.0.0</version>

  <buildtool_depend>ament_cmake</buildtool_depend>
  <depend>rclcpp</depend>
  <depend>geometry_msgs</depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

<a id="5-2-cmakelists"></a>

## 5.2. `CMakeLists.txt`

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB5_2_10["5.2. `CMakeLists.txt`"]
    SUB5_2_10 --> SUB5_2_10_1["find_package"]
    SUB5_2_10 --> SUB5_2_10_2["add_executable"]
    SUB5_2_10 --> SUB5_2_10_3["ament_target_dependencies"]
    SUB5_2_10 --> SUB5_2_10_4["install"]
```


Localiza dependencias:

```cmake
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(geometry_msgs REQUIRED)
```

Crea un ejecutable:

```cmake
add_executable(cpp_node src/nodo.cpp)
ament_target_dependencies(cpp_node rclcpp)
```

Lo instala para que `ros2 run` pueda encontrarlo:

```cmake
install(TARGETS
  cpp_node
  DESTINATION lib/${PROJECT_NAME}
)
```

La sintaxis de CMake/C++ se explica solo lo necesario para entender el build. Para clases, cabeceras, `std::shared_ptr`, etc. consulta [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp).

<a id="5-3-recursos-share"></a>

## 5.3. Instalar `launch/` y `config/`

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB5_3_11["5.3. Instalar `launch/` y `config/`"]
    SUB5_3_11 --> SUB5_3_11_1["declarar"]
    SUB5_3_11 --> SUB5_3_11_2["sustituir"]
    SUB5_3_11 --> SUB5_3_11_3["aplicar"]
    SUB5_3_11 --> SUB5_3_11_4["verificar"]
```


El repositorio usa:

```cmake
install(DIRECTORY
  launch
  config
  DESTINATION share/${PROJECT_NAME}
)
```

Eso hace que recursos no ejecutables estén disponibles en el directorio `share/<paquete>` del workspace instalado.

---


## 📝 Mini resumen del apartado 5

En este apartado se ha desarrollado **Paquete C++ con `ament_cmake`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **5.1. `package.xml`:** debe poder relacionarse con el objetivo general de **Paquete C++ con `ament_cmake`** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **5.2. `CMakeLists.txt`:** debe poder relacionarse con el objetivo general de **Paquete C++ con `ament_cmake`** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **5.3. Instalar `launch/` y `config/`:** debe poder relacionarse con el objetivo general de **Paquete C++ con `ament_cmake`** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="6-paquete-python-con-ament-python"></a>

# 6. Paquete Python con `ament_python`

## 📚 Bibliografía y enlaces de interés

- [Creating a Python publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) — Ejemplo oficial de paquete `ament_python`.
- [Python packaging in ROS 2](https://docs.ros.org/en/iron/How-To-Guides/Using-Python-Packages.html) — Uso de paquetes Python dentro de ROS 2.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    S6["6. Paquete Python con `ament_python`"]
    S6 --> S6_1["6.1. `console_scripts`"]
    S6 --> S6_2["6.2. Instalar launch y configuración"]
```
El repositorio utiliza:

- [https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/setup.py](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/setup.py)
- [https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/setup.cfg](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/setup.cfg)
- [https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/package.xml)

<a id="6-1-entry-points"></a>

## 6.1. `console_scripts`

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB6_1_12["6.1. `console_scripts`"]
    SUB6_1_12 --> SUB6_1_12_1["entry point"]
    SUB6_1_12 --> SUB6_1_12_2["módulo:function"]
    SUB6_1_12 --> SUB6_1_12_3["instalación"]
    SUB6_1_12 --> SUB6_1_12_4["ros2 run"]
```


En `setup.py`, los entry points relacionan un nombre ejecutable ROS 2 con una función Python:

```python
entry_points={
    'console_scripts': [
        'python_node = paquete_python.nodo:main',
        'python_publisher = paquete_python.publisher:main',
    ],
},
```

Después de compilar y sourcear:

```bash
ros2 run paquete_python python_node
```

<a id="6-2-data-files"></a>

## 6.2. Instalar launch y configuración

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB6_2_13["6.2. Instalar launch y configuración"]
    SUB6_2_13 --> SUB6_2_13_1["declarar"]
    SUB6_2_13 --> SUB6_2_13_2["sustituir"]
    SUB6_2_13 --> SUB6_2_13_3["aplicar"]
    SUB6_2_13 --> SUB6_2_13_4["verificar"]
```


El repositorio incluye en `data_files`:

```python
(os.path.join('share', package_name, 'launch'), glob('launch/*.launch.*')),
(os.path.join('share', package_name, 'config'), glob('config/*.yaml')),
```

Eso permite que `ros2 launch` y otros nodos localicen esos recursos desde el paquete instalado.

> **Conceptos Python:** módulos, imports, paquetes y funciones se desarrollan en [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python).

---


## 📝 Mini resumen del apartado 6

En este apartado se ha desarrollado **Paquete Python con `ament_python`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **6.1. `console_scripts`:** debe poder relacionarse con el objetivo general de **Paquete Python con `ament_python`** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **6.2. Instalar launch y configuración:** debe poder relacionarse con el objetivo general de **Paquete Python con `ament_python`** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="7-dependencias-y-rosdep"></a>

# 7. Dependencias y `rosdep`

## 📚 Bibliografía y enlaces de interés

- [rosdep documentation](https://docs.ros.org/en/independent/api/rosdep/html/) — Resolución de dependencias del sistema.
- [Dependency management with rosdep](https://docs.ros.org/en/iron/Tutorials/Intermediate/Rosdep.html) — Uso de `rosdep` con un workspace.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    S7["7. Dependencias y `rosdep`"]
    S7 --> S7_1["Concepto"]
    S7 --> S7_2["Configuración"]
    S7 --> S7_3["Ejecución"]
    S7 --> S7_4["Verificación"]
```
`package.xml` declara de qué depende cada paquete. `rosdep` traduce esas dependencias ROS a paquetes del sistema cuando es posible.

Desde la raíz del workspace:

```bash
rosdep install --from-paths src --ignore-src -r -y --rosdistro iron
```

Flujo recomendado después de clonar un workspace:

```text
Clonar / copiar código
        ↓
rosdep install
        ↓
colcon build
        ↓
source install/setup.bash
        ↓
ros2 run / ros2 launch
```

---


## 📝 Mini resumen del apartado 7

En este apartado se ha desarrollado **Dependencias y `rosdep`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="8-paquetes-de-interfaces"></a>

# 8. Paquetes de interfaces

## 📚 Bibliografía y enlaces de interés

- [Creating custom msg/srv interfaces](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Generación de interfaces personalizadas.
- [About ROS 2 interfaces](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Concepto de `msg`, `srv` y `action`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    S8["8. Paquetes de interfaces"]
    S8 --> S8_1["package.xml"]
    S8 --> S8_2["Build type"]
    S8 --> S8_3["Código"]
    S8 --> S8_4["Recursos"]
```
El repositorio incluye `interfaces_paquete_python`, un paquete dedicado a generar interfaces consumidas desde Python, y también genera interfaces dentro de `paquete_cpp`.

> [!NOTE]
> Como criterio de diseño, una interfaz reutilizada por varios paquetes suele ser más limpia en un **paquete de interfaces dedicado**, independiente de la implementación C++/Python. En una fase posterior revisaremos si conviene eliminar la duplicación entre `interfaces_paquete_python` y `paquete_cpp`.

La generación se estudia en profundidad en:

> [Interfaces y Tipos de Datos → Interfaces personalizadas](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#5-interfaces-personalizadas)

---


## 📝 Mini resumen del apartado 8

En este apartado se ha desarrollado **Paquetes de interfaces**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="9-errores-habituales-y-flujo-de-trabajo"></a>

# 9. Errores habituales y flujo de trabajo

## 📚 Bibliografía y enlaces de interés

- [colcon build troubleshooting](https://colcon.readthedocs.io/) — Opciones y diagnóstico de construcción.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    S9["9. Errores habituales y flujo de trabajo"]
    S9 --> S9_1["Síntoma"]
    S9 --> S9_2["Causa"]
    S9 --> S9_3["Diagnóstico"]
    S9 --> S9_4["Solución"]
```
| Problema | Causa frecuente | Acción |
|---|---|---|
| `Package not found` | workspace no sourceado | `source install/setup.bash` |
| el ejecutable no aparece | no está instalado en CMake/setup.py | revisar `install(TARGETS...)` o `console_scripts` |
| CMake no encuentra una dependencia | falta `find_package` o paquete del sistema | revisar `package.xml`, `rosdep`, `CMakeLists.txt` |
| cambios de interfaz no aparecen | no se recompiló el paquete | reconstruir paquete y consumidores |
| se mezclan versiones antiguas | overlay viejo activo | abrir terminal limpia y reconstruir |

### Resumen rápido

```bash
source /opt/ros/iron/setup.bash
cd ~/ros2_tutorial
rosdep install --from-paths src --ignore-src -r -y --rosdistro iron
colcon build --symlink-install
source install/setup.bash
```

---

<a id="continuacion"></a>

---

## 📝 Mini resumen del apartado 9

En este apartado se ha desarrollado **Errores habituales y flujo de trabajo**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="repositorio-legacy"></a>


# 10. Organización del repositorio durante la transición

## 📚 Bibliografía y enlaces de interés

- [Creating a package](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html)
- [colcon documentation](https://colcon.readthedocs.io/)
- [ament_cmake documentation](https://docs.ros.org/en/iron/How-To-Guides/Ament-CMake-Documentation.html)

## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    R["Repositorio ROS2"] --> L["legacy/"]
    L --> C["paquete_cpp"]
    L --> P["paquete_python"]
    L --> I["interfaces_paquete_python"]
    R --> F["Código futuro"]
```

El código existente no se elimina ni se reescribe silenciosamente. Se conservará íntegro bajo `legacy/` para que las explicaciones históricas sigan siendo reproducibles y para poder comparar posteriormente la primera versión con una implementación nueva.

Estructura prevista durante esta etapa:

```text
ROS2/
├── README.md
└── legacy/
    ├── paquete_cpp/
    ├── paquete_python/
    └── interfaces_paquete_python/
```

Cuando aparezca código nuevo, no debe copiar automáticamente esta organización. Primero se diseñarán responsabilidades y dependencias; después se decidirá la estructura de paquetes.

## 📝 Mini resumen del apartado 10

`legacy/` es una referencia histórica y didáctica. No debe confundirse con la arquitectura recomendada para la futura implementación.

## ➡️ Siguiente lectura recomendada

### [3. Nodos →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)

> [3. Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
