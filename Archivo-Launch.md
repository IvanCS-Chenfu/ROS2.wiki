<a id="inicio"></a>

# Archivo Launch

> El sistema Launch describe cómo arrancar y configurar **varios procesos/nodos como un único sistema**, evitando abrir y configurar cada terminal manualmente.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Comando | `ros2 launch <paquete> <archivo>` |
| Formatos soportados | Python, XML, YAML |
| Formatos usados aquí | Python y XML |
| Puede configurar | nodos, procesos, argumentos, parámetros, remapping, namespaces, includes, condiciones |

---

## 🧭 Antes de leer esta página

- [Workspace y Paquete](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)
- [Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)
- [Parámetros](https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros)

---

<a id="indice"></a>

## 📑 Índice

1. [Qué problema resuelve Launch](#1-que-problema-resuelve-launch)
2. [Dónde se guardan e instalan](#2-donde-se-guardan-e-instalan)
3. [Launch en Python](#3-launch-en-python)
4. [Launch en XML](#4-launch-en-xml)
5. [Argumentos y substitutions](#5-argumentos-y-substitutions)
6. [Parámetros y remapping](#6-parametros-y-remapping)
7. [Namespaces](#7-namespaces)
8. [Include y composición de launch files](#8-include-y-composicion-de-launch-files)
9. [Condiciones, procesos y eventos](#9-condiciones-procesos-y-eventos)
10. [Ejemplos del repositorio y mejoras pendientes](#10-ejemplos-del-repositorio-y-mejoras-pendientes)
11. [CLI y errores habituales](#11-cli-y-errores-habituales)

---

<a id="1-que-problema-resuelve-launch"></a>

# 1. ¿Qué problema resuelve Launch?

## Bibliografía y enlaces de interés

- [About ROS 2 Launch](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Objetivo y responsabilidades del sistema Launch.
- [Launch tutorials](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Launch-Main.html) — Tutoriales oficiales de Launch.

Un robot real puede necesitar decenas de nodos y configuraciones. Launch convierte esa configuración en un artefacto versionable:

```text
Sin Launch                    Con Launch
----------                    ----------
Terminal 1 → nodo A           ros2 launch mi_robot bringup.launch.py
Terminal 2 → nodo B                   │
Terminal 3 → nodo C                   ├── nodo A
param set...                          ├── nodo B
remaps...                             ├── nodo C
namespaces...                         └── parámetros/remaps
```

---

<a id="2-donde-se-guardan-e-instalan"></a>

# 2. Dónde se guardan e instalan

## Bibliografía y enlaces de interés

- [Using ROS 2 launch for large projects](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html) — Organización de launch files.
- [ament_cmake resource installation](https://docs.ros.org/en/iron/How-To-Guides/Ament-CMake-Documentation.html) — Instalación de directorios en share.

Convención habitual:

```text
mi_paquete/
└── launch/
    ├── bringup.launch.py
    └── sensors.launch.xml
```

El repositorio actual ya usa `launch/` tanto en `paquete_cpp` como en `paquete_python`.

Imágenes conservadas:

<p align="center">
  <img width="165" alt="Directorio launch XML en paquete" src="https://github.com/user-attachments/assets/c378c078-909b-4d63-82d1-846fc3fbe7f0" />
  <img width="165" alt="Archivo launch XML" src="https://github.com/user-attachments/assets/62876b79-5b37-46d2-b1b1-2ddd28ad0fa3" />
</p>

<p align="center">
  <img width="165" alt="Directorio launch Python en paquete" src="https://github.com/user-attachments/assets/858f295f-1e2b-49ef-86a6-a79a98c600f8" />
  <img width="165" alt="Archivo launch Python" src="https://github.com/user-attachments/assets/bbde5d17-2ca0-4a3a-89c0-2751b898e413" />
</p>

En CMake:

```cmake
install(DIRECTORY launch
  DESTINATION share/${PROJECT_NAME})
```

En `setup.py`:

```python
(os.path.join('share', package_name, 'launch'), glob('launch/*.launch.*')),
```

---

<a id="3-launch-en-python"></a>

# 3. Launch en Python

## Bibliografía y enlaces de interés

- [Creating a launch file](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Creating-Launch-Files.html) — Sintaxis básica de launch Python/XML.
- [launch_ros Node API](https://docs.ros.org/en/iron/p/launch_ros/launch_ros.actions.html) — Acción `Node` de `launch_ros`.

Estructura mínima:

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    nodo = Node(
        package='paquete_python',
        executable='python_node',
        name='mi_nodo',
        output='screen',
    )

    return LaunchDescription([nodo])
```

Campos habituales de `Node`:

| Campo | Función |
|---|---|
| `package` | paquete que contiene el ejecutable |
| `executable` | ejecutable instalado |
| `name` | nombre ROS del nodo |
| `namespace` | namespace |
| `output` | salida de consola |
| `arguments` | argumentos del proceso |
| `parameters` | parámetros ROS |
| `remappings` | remapping de nombres ROS |

La sintaxis de listas, imports y funciones pertenece a Python; consulta [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) si necesitas profundizar.

---

<a id="4-launch-en-xml"></a>

# 4. Launch en XML

## Bibliografía y enlaces de interés

- [XML launch format](https://docs.ros.org/en/iron/How-To-Guides/Launch-file-different-formats.html) — Correspondencia entre Python, XML y YAML.
- [Creating launch files](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Creating-Launch-Files.html) — Ejemplos básicos.

Ejemplo equivalente:

```xml
<launch>
  <node
    pkg="paquete_python"
    exec="python_node"
    name="mi_nodo"
    output="screen"/>
</launch>
```

Python ofrece toda la expresividad del lenguaje; XML suele resultar más declarativo y compacto. No existe obligación de usar un único formato en todo proyecto, aunque la consistencia facilita mantenimiento.

---

<a id="5-argumentos-y-substitutions"></a>

# 5. Argumentos y substitutions

## Bibliografía y enlaces de interés

- [Using substitutions](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-Substitutions.html) — Launch arguments y `LaunchConfiguration`.

Los argumentos permiten reutilizar un launch file sin editarlo.

Python:

```python
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration

robot_name = LaunchConfiguration('robot_name')

declare_robot_name = DeclareLaunchArgument(
    'robot_name',
    default_value='robot1')
```

XML:

```xml
<arg name="robot_name" default="robot1"/>
```

Llamada:

```bash
ros2 launch mi_paquete bringup.launch.py robot_name:=robot2
```

> **Diferencia importante:** `arguments=[...]` de `Node` son argumentos del proceso ejecutable; `parameters=[...]` son parámetros ROS; `LaunchConfiguration(...)` es una sustitución evaluada por Launch.

---

<a id="6-parametros-y-remapping"></a>

# 6. Parámetros y remapping

## Bibliografía y enlaces de interés

- [Launch parameters](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html) — Configuración de parámetros en Launch.
- [Static remapping design](https://design.ros2.org/articles/static_remapping.html) — Reglas de remapping.

Parámetros inline:

```python
Node(
    package='paquete_python',
    executable='python_parametros',
    parameters=[{'nombre_parametro': 'OLA PEPSICOLA'}],
)
```

Archivo YAML:

```python
Node(
    package='paquete_cpp',
    executable='cpp_parametros',
    parameters=[params_file],
)
```

Remapping:

```python
Node(
    package='paquete_python',
    executable='python_publisher',
    remappings=[('/nombre_topico', '/cmd_vel')],
)
```

XML equivalente:

```xml
<node pkg="paquete_python" exec="python_publisher">
  <remap from="/nombre_topico" to="/cmd_vel"/>
  <param name="nombre_parametro" value="valor"/>
</node>
```

---

<a id="7-namespaces"></a>

# 7. Namespaces

## Bibliografía y enlaces de interés

- [ROS names design](https://design.ros2.org/articles/topic_and_service_names.html) — Resolución de nombres y namespaces.

Launch permite lanzar el mismo sistema varias veces con espacios de nombres distintos:

```python
Node(
    package='paquete_python',
    executable='python_node',
    namespace='robot1',
)
```

Resultado:

```text
/robot1/nombre_nodo
```

Esto es especialmente útil en sistemas multi-robot o para agrupar sensores/componentes.

---

<a id="8-include-y-composicion-de-launch-files"></a>

# 8. Include y composición de launch files

## Bibliografía y enlaces de interés

- [Large projects with Launch](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html) — Separación y reutilización de launch files.

Un único archivo gigante es difícil de mantener. Un robot puede organizarse así:

```text
bringup.launch.py
├── sensors.launch.py
├── localization.launch.py
├── navigation.launch.py
└── visualization.launch.py
```

Python utiliza `IncludeLaunchDescription` para incluir otra descripción y puede pasarle argumentos.

> **TODO — código futuro:** crear un `bringup.launch.py` del repositorio que incluya sub-launch files de comunicación, parámetros y TF2.

---

<a id="9-condiciones-procesos-y-eventos"></a>

# 9. Condiciones, procesos y eventos

## Bibliografía y enlaces de interés

- [Launch event handlers](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-Event-Handlers.html) — Reacción a inicio/final/salida de procesos.
- [Launch substitutions](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-Substitutions.html) — Condiciones y configuración dinámica.

Launch también puede:

- ejecutar procesos que no son nodos ROS mediante `ExecuteProcess`;
- activar elementos condicionalmente;
- reaccionar a eventos de procesos;
- retrasar acciones;
- registrar handlers de shutdown/exit.

Estas herramientas permiten describir **orquestación**, no lógica de control del robot. La lógica operativa debe seguir viviendo en nodos.

---

<a id="10-ejemplos-del-repositorio-y-mejoras-pendientes"></a>

# 10. Ejemplos del repositorio y mejoras pendientes

## Bibliografía y enlaces de interés

- [Repositorio — launch Python C++ package](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.py) — Launch Python actual del paquete C++.
- [Repositorio — launch XML Python package](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/launch/launch.launch.xml) — Launch XML actual del paquete Python.

Archivos actuales:

- [`paquete_cpp/launch/launch.launch.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.py)
- [`paquete_cpp/launch/launch.launch.xml`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.xml)
- [`paquete_python/launch/launch.launch.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/launch/launch.launch.py)
- [`paquete_python/launch/launch.launch.xml`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/launch/launch.launch.xml)

> [!WARNING]
> **Mejora pendiente 1:** los launch Python actuales construyen `declare = [DeclareLaunchArgument(...), ...]` y después insertan `declare + [Cliente_*]` como **un elemento dentro** de la lista pasada a `LaunchDescription`. Eso produce una lista anidada en vez de acciones individuales. Debe quedar, por ejemplo, `LaunchDescription(declare + [Node_py, ..., Cliente_py, ...])` o desempaquetarse con `*declare`.

> [!WARNING]
> **Mejora pendiente 2:** en `paquete_python/launch/launch.launch.xml` el ejecutable `python_service` recibe el nombre `nombre_cliente_py` y `python_cliente` recibe `nombre_servicio_py`. Los nombres están intercambiados respecto a su responsabilidad.

La wiki utiliza patrones correctos en los ejemplos explicativos, pero los enlaces al repositorio permanecen marcados hasta corregir los archivos reales en la segunda fase.

---

<a id="11-cli-y-errores-habituales"></a>

# 11. CLI y errores habituales

## Bibliografía y enlaces de interés

- [Launch CLI](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Uso de `ros2 launch`.

```bash
ros2 launch paquete_python launch.launch.py
ros2 launch paquete_python launch.launch.xml
```

Ver argumentos declarados:

```bash
ros2 launch paquete_python launch.launch.py --show-args
```

| Problema | Comprobar |
|---|---|
| archivo no aparece | se instaló `launch/` y se recompiló/sourceó |
| executable not found | nombre de ejecutable instalado, no nombre de archivo fuente |
| parámetros ignorados | nombre/namespace del nodo y YAML |
| remapping no surte efecto | nombre original exacto y resolución de namespace |
| launch falla al construir descripción | tipos de acciones/listas y substitutions |

> **TODO — vídeo importante:** lanzar el sistema completo y visualizar en `rqt_graph` qué nodos aparecen, sus nombres, parámetros y remappings.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [8. Herramientas e Inspección →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion)

> **Siguiente lectura recomendada:**  
> [8. Herramientas e Inspección](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
