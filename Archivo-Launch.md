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

1. [¿Qué problema resuelve Launch?](#1-que-problema-resuelve-launch)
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
12. [Auditoría guiada del Launch `legacy`](#auditoria-launch-legacy)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    H["Archivo Launch"]
    H --> A1["1. ¿Qué problema resuelve Launch?"]
    click A1 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#1-que-problema-resuelve-launch" "Ir a 1"
    H --> A2["2. Dónde se guardan e instalan"]
    click A2 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#2-donde-se-guardan-e-instalan" "Ir a 2"
    H --> A3["3. Launch en Python"]
    click A3 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#3-launch-en-python" "Ir a 3"
    H --> A4["4. Launch en XML"]
    click A4 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#4-launch-en-xml" "Ir a 4"
    H --> A5["5. Argumentos y substitutions"]
    click A5 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#5-argumentos-y-substitutions" "Ir a 5"
    H --> A6["6. Parámetros y remapping"]
    click A6 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#6-parametros-y-remapping" "Ir a 6"
    H --> A7["7. Namespaces"]
    click A7 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#7-namespaces" "Ir a 7"
    H --> A8["8. Include y composición de launch files"]
    click A8 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#8-include-y-composicion-de-launch-files" "Ir a 8"
    H --> A9["9. Condiciones, procesos y eventos"]
    click A9 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#9-condiciones-procesos-y-eventos" "Ir a 9"
    H --> A10["10. Ejemplos del repositorio y mejoras pendientes"]
    click A10 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#10-ejemplos-del-repositorio-y-mejoras-pendientes" "Ir a 10"
    H --> A11["11. CLI y errores habituales"]
    click A11 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#11-cli-y-errores-habituales" "Ir a 11"
    H --> A12["12. Auditoría guiada del Launch `legacy`"]
    click A12 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#auditoria-launch-legacy" "Ir a 12"
```
---


<a id="1-que-problema-resuelve-launch"></a>

# 1. ¿Qué problema resuelve Launch?

## 📚 Bibliografía y enlaces de interés

- [About ROS 2 Launch](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Objetivo y responsabilidades del sistema Launch.
- [Launch tutorials](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Launch-Main.html) — Tutoriales oficiales de Launch.


- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    S1["1. ¿Qué problema resuelve Launch?"]
    S1 --> S1_1["Acciones"]
    S1 --> S1_2["Substitutions"]
    S1 --> S1_3["Parámetros"]
    S1 --> S1_4["Composición"]
```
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


## 📝 Mini resumen del apartado 1

En este apartado se ha desarrollado **¿Qué problema resuelve Launch?**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **declarar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **sustituir:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **aplicar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **verificar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="2-donde-se-guardan-e-instalan"></a>

# 2. Dónde se guardan e instalan

## 📚 Bibliografía y enlaces de interés

- [Using ROS 2 launch for large projects](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html) — Organización de launch files.
- [ament_cmake resource installation](https://docs.ros.org/en/iron/How-To-Guides/Ament-CMake-Documentation.html) — Instalación de directorios en share.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    S2["2. Dónde se guardan e instalan"]
    S2 --> S2_1["Plataforma objetivo"]
    S2 --> S2_2["Paquetes"]
    S2 --> S2_3["Entorno"]
    S2 --> S2_4["Verificación"]
```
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


## 📝 Mini resumen del apartado 2

En este apartado se ha desarrollado **Dónde se guardan e instalan**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="3-launch-en-python"></a>

# 3. Launch en Python

## 📚 Bibliografía y enlaces de interés

- [Creating a launch file](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Creating-Launch-Files.html) — Sintaxis básica de launch Python/XML.
- [launch_ros Node API](https://docs.ros.org/en/iron/p/launch_ros/launch_ros.actions.html) — Acción `Node` de `launch_ros`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    S3["3. Launch en Python"]
    S3 --> S3_1["Acciones"]
    S3 --> S3_2["Substitutions"]
    S3 --> S3_3["Parámetros"]
    S3 --> S3_4["Composición"]
```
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


## 📝 Mini resumen del apartado 3

En este apartado se ha desarrollado **Launch en Python**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **API Python:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **objetos:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **ejecución:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **validación:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="4-launch-en-xml"></a>

# 4. Launch en XML

## 📚 Bibliografía y enlaces de interés

- [XML launch format](https://docs.ros.org/en/iron/How-To-Guides/Launch-file-different-formats.html) — Correspondencia entre Python, XML y YAML.
- [Creating launch files](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Creating-Launch-Files.html) — Ejemplos básicos.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    S4["4. Launch en XML"]
    S4 --> S4_1["Acciones"]
    S4 --> S4_2["Substitutions"]
    S4 --> S4_3["Parámetros"]
    S4 --> S4_4["Composición"]
```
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


## 📝 Mini resumen del apartado 4

En este apartado se ha desarrollado **Launch en XML**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **declarar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **sustituir:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **aplicar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **verificar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="5-argumentos-y-substitutions"></a>

# 5. Argumentos y substitutions

## 📚 Bibliografía y enlaces de interés

- [Using substitutions](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-Substitutions.html) — Launch arguments y `LaunchConfiguration`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Launch-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    S5["5. Argumentos y substitutions"]
    S5 --> S5_1["Concepto"]
    S5 --> S5_2["Configuración"]
    S5 --> S5_3["Ejecución"]
    S5 --> S5_4["Verificación"]
```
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


## 📝 Mini resumen del apartado 5

En este apartado se ha desarrollado **Argumentos y substitutions**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **DeclareLaunchArgument:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **LaunchConfiguration:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **default:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **override:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="6-parametros-y-remapping"></a>

# 6. Parámetros y remapping

## 📚 Bibliografía y enlaces de interés

- [Launch parameters](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html) — Configuración de parámetros en Launch.
- [Static remapping design](https://design.ros2.org/articles/static_remapping.html) — Reglas de remapping.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    S6["6. Parámetros y remapping"]
    S6 --> S6_1["Declaración"]
    S6 --> S6_2["Lectura"]
    S6 --> S6_3["Cambio"]
    S6 --> S6_4["Persistencia"]
```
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


## 📝 Mini resumen del apartado 6

En este apartado se ha desarrollado **Parámetros y remapping**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **nombre original:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **regla:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **nombre resuelto:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **verificación:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="7-namespaces"></a>

# 7. Namespaces

## 📚 Bibliografía y enlaces de interés

- [ROS names design](https://design.ros2.org/articles/topic_and_service_names.html) — Resolución de nombres y namespaces.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Launch-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    S7["7. Namespaces"]
    S7 --> S7_1["Concepto"]
    S7 --> S7_2["Configuración"]
    S7 --> S7_3["Ejecución"]
    S7 --> S7_4["Verificación"]
```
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


## 📝 Mini resumen del apartado 7

En este apartado se ha desarrollado **Namespaces**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **namespace:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **FQN:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **aislamiento:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **reutilización:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="8-include-y-composicion-de-launch-files"></a>

# 8. Include y composición de launch files

## 📚 Bibliografía y enlaces de interés

- [Large projects with Launch](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html) — Separación y reutilización de launch files.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Launch-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    S8["8. Include y composición de launch files"]
    S8 --> S8_1["Acciones"]
    S8 --> S8_2["Substitutions"]
    S8 --> S8_3["Parámetros"]
    S8 --> S8_4["Composición"]
```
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


## 📝 Mini resumen del apartado 8

En este apartado se ha desarrollado **Include y composición de launch files**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **declarar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **sustituir:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **aplicar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **verificar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="9-condiciones-procesos-y-eventos"></a>

# 9. Condiciones, procesos y eventos

## 📚 Bibliografía y enlaces de interés

- [Launch event handlers](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-Event-Handlers.html) — Reacción a inicio/final/salida de procesos.
- [Launch substitutions](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-Substitutions.html) — Condiciones y configuración dinámica.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    S9["9. Condiciones, procesos y eventos"]
    S9 --> S9_1["Concepto"]
    S9 --> S9_2["Configuración"]
    S9 --> S9_3["Ejecución"]
    S9 --> S9_4["Verificación"]
```
Launch también puede:

- ejecutar procesos que no son nodos ROS mediante `ExecuteProcess`;
- activar elementos condicionalmente;
- reaccionar a eventos de procesos;
- retrasar acciones;
- registrar handlers de shutdown/exit.

Estas herramientas permiten describir **orquestación**, no lógica de control del robot. La lógica operativa debe seguir viviendo en nodos.

---


## 📝 Mini resumen del apartado 9

En este apartado se ha desarrollado **Condiciones, procesos y eventos**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **IfCondition:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **procesos:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **eventos:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **orden:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="10-ejemplos-del-repositorio-y-mejoras-pendientes"></a>

# 10. Ejemplos del repositorio y mejoras pendientes

## 📚 Bibliografía y enlaces de interés

- [Repositorio — launch Python C++ package](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/launch/launch.launch.py) — Launch Python actual del paquete C++.
- [Repositorio — launch XML Python package](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/launch/launch.launch.xml) — Launch XML actual del paquete Python.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    S10["10. Ejemplos del repositorio y mejoras pendientes"]
    S10 --> S10_1["Concepto"]
    S10 --> S10_2["Configuración"]
    S10 --> S10_3["Ejecución"]
    S10 --> S10_4["Verificación"]
```
Archivos actuales:

- [`legacy/paquete_cpp/launch/launch.launch.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/launch/launch.launch.py)
- [`legacy/paquete_cpp/launch/launch.launch.xml`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/launch/launch.launch.xml)
- [`legacy/paquete_python/launch/launch.launch.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/launch/launch.launch.py)
- [`legacy/paquete_python/launch/launch.launch.xml`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/launch/launch.launch.xml)

> [!WARNING]
> **Mejora pendiente 1:** los launch Python actuales construyen `declare = [DeclareLaunchArgument(...), ...]` y después insertan `declare + [Cliente_*]` como **un elemento dentro** de la lista pasada a `LaunchDescription`. Eso produce una lista anidada en vez de acciones individuales. Debe quedar, por ejemplo, `LaunchDescription(declare + [Node_py, ..., Cliente_py, ...])` o desempaquetarse con `*declare`.

> [!WARNING]
> **Mejora pendiente 2:** en `legacy/paquete_python/launch/launch.launch.xml` el ejecutable `python_service` recibe el nombre `nombre_cliente_py` y `python_cliente` recibe `nombre_servicio_py`. Los nombres están intercambiados respecto a su responsabilidad.

La wiki utiliza patrones correctos en los ejemplos explicativos, pero los enlaces al repositorio permanecen marcados hasta corregir los archivos reales en la segunda fase.

---


## 📝 Mini resumen del apartado 10

En este apartado se ha desarrollado **Ejemplos del repositorio y mejoras pendientes**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="11-cli-y-errores-habituales"></a>

# 11. CLI y errores habituales

## 📚 Bibliografía y enlaces de interés

- [Launch CLI](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Uso de `ros2 launch`.


- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Launch-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 11

```mermaid
flowchart LR
    S11["11. CLI y errores habituales"]
    S11 --> S11_1["Síntoma"]
    S11 --> S11_2["Causa"]
    S11 --> S11_3["Diagnóstico"]
    S11 --> S11_4["Solución"]
```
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

---

## 📝 Mini resumen del apartado 11

En este apartado se ha desarrollado **CLI y errores habituales**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **list:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **show/info:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **invocar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **validar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="auditoria-launch-legacy"></a>


# 12. Auditoría guiada del Launch `legacy`

## 📚 Bibliografía y enlaces de interés

- [Launch concept](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html)
- [Using substitutions](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-Substitutions.html)
- [Using event handlers](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-Event-Handlers.html)

## 🧠 Mapa del apartado 12

```mermaid
flowchart LR
    LD["LaunchDescription"] --> A["Actions"]
    A --> N["Node"]
    A --> ARG["DeclareLaunchArgument"]
    A --> INC["Include"]
    A --> EVT["Eventos / condiciones"]
```

### Python histórico

```python
from launch import LaunchDescription
from launch_ros.actions import Node

from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration

from launch.substitutions import PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare

def generate_launch_description():
    
    a = LaunchConfiguration('a')
    x = LaunchConfiguration('x')
    y = LaunchConfiguration('y')

    declare = [
        DeclareLaunchArgument('a', default_value='0'),
        DeclareLaunchArgument('x', default_value='0.0'),
        DeclareLaunchArgument('y', default_value='0.0'),
    ]
    
    params_file = PathJoinSubstitution  ([
                                            FindPackageShare('paquete_cpp'), 'config', 'params.yaml'
                                        ])
    
    Node_cpp = Node (
                        package='paquete_cpp',
                        executable='cpp_node',
                        name='nombre_nodo_cpp',
                        output='screen'
                    )
    Publisher_cpp = Node(
                            package='paquete_cpp',
                            executable='cpp_publisher',
                            name='nombre_publisher_cpp',
                            output='screen'
                        )
    Subscriber_cpp = Node   (
                                package='paquete_cpp',
                                executable='cpp_subscriber',
                                name='nombre_subscriber_cpp',
                                output='screen'
                            )
    Cliente_cpp = Node  (
                            package='paquete_cpp',
                            executable='cpp_cliente',
                            name='nombre_cliente_cpp',
                            output='screen',
                            arguments=[a, x, y],
                        )
    Servicio_cpp = Node (
                            package='paquete_cpp',
                            executable='cpp_servicio',
                            name='nombre_servicio_cpp',
                            output='screen'
                        )
    Serv_Act_cpp = Node (
                            package='paquete_cpp',
                            executable='cpp_serv_accion',
                            name='nombre_servicio_accion_cpp',
                            output='screen'
                        )
    Cli_Act_cpp = Node  (
                            package='paquete_cpp',
                            executable='cpp_cli_accion',
                            name='nombre_cliente_accion_cpp',
                            output='screen',
                            arguments=[1, 2],
                        )
    Parametros_cpp = Node   (
                                package='paquete_cpp',
                                executable='cpp_parametros',
                                name='nombre_parametros_cpp',
                                output='screen',
                                parameters= [{
                                                'nombre_parametro': "OLA PEPSICOLA",
                                            }]
                            )
    Node_py = Node  (
                        package='paquete_cpp',
                        executable='nodo.py',
                        name='nombre_nodo_python_c',
                        output='screen'
                    )
    Publisher_py = Node (
                            package='paquete_cpp',
                            executable='publisher.py',
                            name='nombre_publisher_python_c',
                            output='screen'
                        )
    Subscriber_py = Node    (
                                package='paquete_cpp',
                                executable='subscriber.py',
                                name='nombre_subscriber_python_c',
                                output='screen'
                            )
    Servicio_py = Node  (
                            package='paquete_cpp',
                            executable='servicio.py',
                            name='nombre_servicio_python_c',
                            output='screen'
                        )
    Cliente_py = Node   (
                            package='paquete_cpp',
                            executable='cliente.py',
                            name='nombre_cliente_python_c',
                            output='screen',
                            arguments=[a, x, y],
                        )
    Serv_Act_py = Node  (
                            package='paquete_cpp',
                            executable='serv_accion.py',
                            name='nombre_servicio_accion_python_c',
                            output='screen'
                        )
    Cli_Act_py = Node   (
                            package='paquete_cpp',
                            executable='cli_accion.py',
                            name='nombre_cliente_accion_python_c',
                            output='screen',
                            arguments=[1, 2],
                        )
    Parametros_py = Node    (
                                package='paquete_cpp',
                                executable='parametros.py',
                                name='nombre_parametros_python_c',
                                output='screen',
                                parameters= [params_file]
                            )

    
    
    return LaunchDescription([
                                Node_cpp,
                                Publisher_cpp,
                                Subscriber_cpp,
                                declare + [Cliente_cpp],
                                Servicio_cpp,
                                Serv_Act_cpp,
                                Cli_Act_cpp,
                                Parametros_cpp,
                                Node_py,
                                Publisher_py,
                                Subscriber_py,
                                declare + [Cliente_py],
                                Servicio_py,
                                Serv_Act_py,
                                Cli_Act_py,
                                Parametros_py,
                            ])
```

#### Error estructural real: lista anidada

El ejemplo incluye expresiones equivalentes a:

```python
LaunchDescription([
    ...,
    declare + [Cliente_cpp],
    ...,
])
```

`declare + [Cliente_cpp]` devuelve **otra lista**, por lo que se introduce una lista como elemento de la lista de acciones. La intención correcta es aplanar las acciones, por ejemplo:

```python
return LaunchDescription(
    declare + [
        Node_cpp,
        Publisher_cpp,
        Subscriber_cpp,
        Cliente_cpp,
        # ...
    ]
)
```

o desempaquetar una lista con `*declare` dentro de una construcción válida.

#### Otras mejoras

- Declarar cada argumento una sola vez.
- Evitar variables con nombres que solo indican lenguaje si la responsabilidad real es otra.
- Separar launch files grandes por subsistemas e incluirlos cuando la arquitectura crezca.
- Usar `PathJoinSubstitution`/`FindPackageShare` para rutas instalables en lugar de rutas absolutas.

### XML histórico

```xml
<launch>
    <!-- Argumentos a Utilizar al Llamar a los Clientes -->
    <arg name="a" default="0"/>
    <arg name="x" default="0.0"/>
    <arg name="y" default="0.0"/>

    <node pkg="paquete_cpp" exec="cpp_node" name="nombre_nodo_cpp" output="screen"/>
    <node pkg="paquete_cpp" exec="cpp_publisher" name="nombre_publisher_cpp" output="screen"/>
    <node pkg="paquete_cpp" exec="cpp_subscriber" name="nombre_subscriber_cpp" output="screen"/>
    <node pkg="paquete_cpp" exec="cpp_cliente" name="nombre_cliente_cpp" output="screen" args="$(var a) $(var x) $(var y)"/> <!-- Argumentos -->
    <node pkg="paquete_cpp" exec="cpp_servicio" name="nombre_servicio_cpp" output="screen"/>
    <node pkg="paquete_cpp" exec="cpp_serv_accion" name="nombre_servicio_accion_cpp" output="screen"/>
    <node pkg="paquete_cpp" exec="cpp_cli_accion" name="nombre_cliente_accion_cpp" output="screen" args="2 5"/> <!-- Argumentos -->
    <node pkg="paquete_cpp" exec="cpp_parametros" name="nombre_parametros_cpp" output="screen">
        <param name="nombre_parametro" value="OLA PEPSICOLA"/>  <!-- Parámetros -->
    </node>

    <node pkg="paquete_cpp" exec="nodo.py" name="nombre_nodo_python_c" output="screen"/>
    <node pkg="paquete_cpp" exec="publisher.py" name="nombre_publisher_python_c" output="screen"/>
    <node pkg="paquete_cpp" exec="subscriber.py" name="nombre_subscriber_python_c" output="screen"/>
    <node pkg="paquete_cpp" exec="servicio.py" name="nombre_servicio_python_c" output="screen"/>
    <node pkg="paquete_cpp" exec="cliente.py" name="nombre_cliente_python_c" output="screen" args="$(var a) $(var x) $(var y)"/> <!-- Argumentos -->
    <node pkg="paquete_cpp" exec="serv_accion.py" name="nombre_servicio_accion_python_c" output="screen"/>
    <node pkg="paquete_cpp" exec="cli_accion.py" name="nombre_cliente_accion_python_c" output="screen" args="2 5"/> <!-- Argumentos -->
    <node pkg="paquete_cpp" exec="parametros.py" name="nombre_parametros_python_c" output="screen">
        <rosparam file="$(find-pkg-share paquete_cpp)/config/params.yaml"/>    <!-- YAML Parámetros -->
    </node>

</launch>
```

XML y Python expresan muchas de las mismas ideas. Python resulta útil cuando la composición requiere lógica, estructuras y reutilización; XML puede ser muy legible para configuraciones declarativas sencillas.

### ⚠️ Error conceptual a evitar

No enseñar “XML vs Python” como si fueran dos ROS 2 distintos. Ambos describen entidades del sistema de launch y deben explicarse desde los mismos conceptos: acciones, substitutions, parámetros, namespaces, remapping, condiciones e includes.

## 📝 Mini resumen del apartado 12

El launch antiguo contiene ejemplos valiosos pero también un error estructural real. La nueva wiki lo utiliza para enseñar cómo auditar un LaunchDescription en lugar de copiarlo ciegamente.

## ➡️ Siguiente lectura recomendada

### [8. Herramientas e Inspección →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion)

> [8. Herramientas e Inspección](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
