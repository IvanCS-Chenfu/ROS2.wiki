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
3. [Construcción con colcon](#3-construccion-con-colcon)
4. [Paquetes ROS 2](#4-paquetes-ros-2)
5. [Paquete C++ con ament_cmake](#5-paquete-c-con-ament-cmake)
6. [Paquete Python con ament_python](#6-paquete-python-con-ament-python)
7. [Dependencias y rosdep](#7-dependencias-y-rosdep)
8. [Paquetes de interfaces](#8-paquetes-de-interfaces)
9. [Errores habituales y flujo de trabajo](#9-errores-habituales-y-flujo-de-trabajo)

---

<a id="1-entornos-underlay-y-overlay"></a>

# 1. Entornos, underlay y overlay

## Bibliografía y enlaces de interés

- [Creating a workspace](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html) — Conceptos de workspace, underlay y overlay.
- [Configuring ROS 2 environment](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html) — Funcionamiento del `source` de una instalación o workspace.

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

<a id="2-workspace"></a>

# 2. Workspace

## Bibliografía y enlaces de interés

- [Creating a workspace — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html) — Tutorial oficial de workspaces.
- [colcon](https://colcon.readthedocs.io/) — Documentación de la herramienta de build.

Un workspace es un directorio de trabajo que agrupa uno o más paquetes ROS 2.

<a id="2-1-estructura"></a>

## 2.1. Estructura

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

```bash
mkdir -p ~/ros2_tutorial/src
cd ~/ros2_tutorial
```

No hay un comando ROS especial para crear el directorio: lo importante es la convención `src/` y ejecutar `colcon` desde la raíz.

---

<a id="3-construccion-con-colcon"></a>

# 3. Construcción con `colcon`

## Bibliografía y enlaces de interés

- [colcon tutorial](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html) — Construcción de workspaces ROS 2.
- [colcon build verb](https://colcon.readthedocs.io/en/released/reference/verb/build.html) — Opciones de `colcon build`.

<a id="3-1-build-completo"></a>

## 3.1. Construir todo

```bash
cd ~/ros2_tutorial
colcon build
```

<a id="3-2-build-selectivo"></a>

## 3.2. Construir un paquete

```bash
colcon build --packages-select paquete_cpp
```

Construir un paquete y sus dependencias:

```bash
colcon build --packages-up-to paquete_cpp
```

<a id="3-3-symlink-install"></a>

## 3.3. `--symlink-install`

Durante desarrollo Python o de recursos puede ser útil:

```bash
colcon build --symlink-install
```

Reduce la necesidad de reinstalar algunos archivos editables, aunque **los cambios de CMake, interfaces o dependencias siguen requiriendo reconstrucción**.

<a id="3-4-source-overlay"></a>

## 3.4. Activar el resultado

```bash
source install/setup.bash
```

> **Idea clave:** `colcon build` crea/actualiza el software en `install/`; `source install/setup.bash` hace que la shell encuentre ese resultado.

---

<a id="4-paquetes-ros-2"></a>

# 4. Paquetes ROS 2

## Bibliografía y enlaces de interés

- [Creating your first ROS 2 package](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html) — Estructura y creación de paquetes.
- [ament](https://design.ros2.org/articles/ament.html) — Sistema de build utilizado por ROS 2.

Un paquete es la unidad principal de organización y distribución de software en ROS 2. Puede contener nodos, librerías, interfaces, launch files, configuración, tests y otros recursos.

No es correcto pensar que “un paquete es un nodo”: **un paquete puede contener muchos ejecutables o ninguno**.

<a id="4-1-crear-paquete-cpp"></a>

## 4.1. Crear paquete C++

```bash
cd ~/ros2_tutorial/src
ros2 pkg create paquete_cpp --build-type ament_cmake
```

<p align="center">
  <img width="170" alt="Estructura de paquete ament_cmake" src="https://github.com/user-attachments/assets/ce8ab64f-9e42-4385-8f49-5431f83b686a" />
</p>

<a id="4-2-crear-paquete-python"></a>

## 4.2. Crear paquete Python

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

<a id="5-paquete-c-con-ament-cmake"></a>

# 5. Paquete C++ con `ament_cmake`

## Bibliografía y enlaces de interés

- [ament_cmake user documentation](https://docs.ros.org/en/iron/How-To-Guides/Ament-CMake-Documentation.html) — Configuración de paquetes CMake en ROS 2.
- [package.xml format](https://www.ros.org/reps/rep-0149.html) — Formato de manifiesto de paquete.

El repositorio utiliza [https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/CMakeLists.txt](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/CMakeLists.txt) y [https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/package.xml).

<a id="5-1-package-xml"></a>

## 5.1. `package.xml`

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

<a id="6-paquete-python-con-ament-python"></a>

# 6. Paquete Python con `ament_python`

## Bibliografía y enlaces de interés

- [Creating a Python publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) — Ejemplo oficial de paquete `ament_python`.
- [Python packaging in ROS 2](https://docs.ros.org/en/iron/How-To-Guides/Using-Python-Packages.html) — Uso de paquetes Python dentro de ROS 2.

El repositorio utiliza:

- [https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/setup.py](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/setup.py)
- [https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/setup.cfg](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/setup.cfg)
- [https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/package.xml)

<a id="6-1-entry-points"></a>

## 6.1. `console_scripts`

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

El repositorio incluye en `data_files`:

```python
(os.path.join('share', package_name, 'launch'), glob('launch/*.launch.*')),
(os.path.join('share', package_name, 'config'), glob('config/*.yaml')),
```

Eso permite que `ros2 launch` y otros nodos localicen esos recursos desde el paquete instalado.

> **Conceptos Python:** módulos, imports, paquetes y funciones se desarrollan en [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python).

---

<a id="7-dependencias-y-rosdep"></a>

# 7. Dependencias y `rosdep`

## Bibliografía y enlaces de interés

- [rosdep documentation](https://docs.ros.org/en/independent/api/rosdep/html/) — Resolución de dependencias del sistema.
- [Dependency management with rosdep](https://docs.ros.org/en/iron/Tutorials/Intermediate/Rosdep.html) — Uso de `rosdep` con un workspace.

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

<a id="8-paquetes-de-interfaces"></a>

# 8. Paquetes de interfaces

## Bibliografía y enlaces de interés

- [Creating custom msg/srv interfaces](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Generación de interfaces personalizadas.
- [About ROS 2 interfaces](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Concepto de `msg`, `srv` y `action`.

El repositorio incluye `interfaces_paquete_python`, un paquete dedicado a generar interfaces consumidas desde Python, y también genera interfaces dentro de `paquete_cpp`.

> [!NOTE]
> Como criterio de diseño, una interfaz reutilizada por varios paquetes suele ser más limpia en un **paquete de interfaces dedicado**, independiente de la implementación C++/Python. En una fase posterior revisaremos si conviene eliminar la duplicación entre `interfaces_paquete_python` y `paquete_cpp`.

La generación se estudia en profundidad en:

> [Interfaces y Tipos de Datos → Interfaces personalizadas](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#5-interfaces-personalizadas)

---

<a id="9-errores-habituales-y-flujo-de-trabajo"></a>

# 9. Errores habituales y flujo de trabajo

## Bibliografía y enlaces de interés

- [colcon build troubleshooting](https://colcon.readthedocs.io/) — Opciones y diagnóstico de construcción.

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

## ➡️ Continuación de la hoja

### [3. Nodos →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)

> **Siguiente lectura recomendada:**  
> [3. Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
