<a id="inicio"></a>

# Parámetros

> Los parámetros permiten configurar un nodo mediante valores nombrados sin modificar su código fuente para cada configuración.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Concepto | Configuración asociada a nodos |
| APIs | `declare_parameter`, `get_parameter`, callbacks de parámetros |
| Formatos | CLI, código, YAML, Launch |
| Ejemplos | `parametros.cpp`, `parametros.py`, `config/params.yaml` |

---

## 🧭 Antes de leer esta página

- [Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)
- [Workspace y Paquete](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)

---

<a id="indice"></a>

## 📑 Índice

1. [¿Qué es un parámetro?](#1-que-es-un-parametro)
2. [Declarar y leer parámetros](#2-declarar-y-leer-parametros)
   - [2.1. C++](#2-1-cpp)
   - [2.2. Python](#2-2-python)
3. [Tipos de datos](#3-tipos-de-datos)
4. [CLI de parámetros](#4-cli-de-parametros)
5. [Archivos YAML](#5-archivos-yaml)
6. [Descriptores](#6-descriptores)
7. [Cambios dinámicos y callbacks](#7-cambios-dinamicos-y-callbacks)
8. [Parámetros desde Launch](#8-parametros-desde-launch)
9. [Errores habituales y mejoras pendientes](#9-errores-habituales-y-mejoras-pendientes)
10. [Laboratorio guiado — parámetros `legacy`](#laboratorio-parametros-legacy)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    H["Parámetros"]
    H --> A1["1. ¿Qué es un parámetro?"]
    click A1 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#1-que-es-un-parametro" "Ir a 1"
    H --> A2["2. Declarar y leer parámetros"]
    click A2 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#2-declarar-y-leer-parametros" "Ir a 2"
    H --> A3["3. Tipos de datos"]
    click A3 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#3-tipos-de-datos" "Ir a 3"
    H --> A4["4. CLI de parámetros"]
    click A4 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#4-cli-de-parametros" "Ir a 4"
    H --> A5["5. Archivos YAML"]
    click A5 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#5-archivos-yaml" "Ir a 5"
    H --> A6["6. Descriptores"]
    click A6 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#6-descriptores" "Ir a 6"
    H --> A7["7. Cambios dinámicos y callbacks"]
    click A7 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#7-cambios-dinamicos-y-callbacks" "Ir a 7"
    H --> A8["8. Parámetros desde Launch"]
    click A8 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#8-parametros-desde-launch" "Ir a 8"
    H --> A9["9. Errores habituales y mejoras pendientes"]
    click A9 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#9-errores-habituales-y-mejoras-pendientes" "Ir a 9"
    H --> A10["10. Laboratorio guiado — parámetros `legacy`"]
    click A10 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros#laboratorio-parametros-legacy" "Ir a 10"
```
---


<a id="1-que-es-un-parametro"></a>

# 1. ¿Qué es un parámetro?

## 📚 Bibliografía y enlaces de interés

- [Understanding ROS 2 parameters](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Introducción y CLI.
- [About parameters](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Modelo conceptual de parámetros.


- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    S1["1. ¿Qué es un parámetro?"]
    S1 --> S1_1["Declaración"]
    S1 --> S1_2["Lectura"]
    S1 --> S1_3["Cambio"]
    S1 --> S1_4["Persistencia"]
```
Un parámetro pertenece a un nodo y se identifica por un nombre. Ejemplos reales en un robot:

```text
camera.frame_rate = 30
controller.max_velocity = 0.6
planner.allow_reverse = true
robot_name = "robot_1"
```

No son variables globales del grafo. El cliente de parámetros consulta/modifica valores a través de los servicios de parámetros expuestos por el nodo.

---


## 📝 Mini resumen del apartado 1

En este apartado se ha desarrollado **¿Qué es un parámetro?**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="2-declarar-y-leer-parametros"></a>

# 2. Declarar y leer parámetros

## 📚 Bibliografía y enlaces de interés

- [Using parameters in a class C++](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-CPP.html) — Ejemplo de parámetros con `rclcpp`.
- [Using parameters in a class Python](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-Python.html) — Ejemplo de parámetros con `rclpy`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    S2["2. Declarar y leer parámetros"]
    S2 --> S2_1["2.1. C++"]
    S2 --> S2_2["2.2. Python"]
```
<a id="2-1-cpp"></a>

## 2.1. C++

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB2_1_1["2.1. C++"]
    SUB2_1_1 --> SUB2_1_1_1["API C++"]
    SUB2_1_1 --> SUB2_1_1_2["tipos"]
    SUB2_1_1 --> SUB2_1_1_3["construcción"]
    SUB2_1_1 --> SUB2_1_1_4["validación"]
```


Código completo:

- [`legacy/paquete_cpp/src/parametros.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/src/parametros.cpp)

Patrón:

```cpp
this->declare_parameter<std::string>(
    "nombre_parametro",
    "valor_por_defecto_cpp");

auto valor = this->get_parameter("nombre_parametro").as_string();
RCLCPP_INFO(this->get_logger(), "nombre_parametro = '%s'", valor.c_str());
```

<a id="2-2-python"></a>

## 2.2. Python

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB2_2_2["2.2. Python"]
    SUB2_2_2 --> SUB2_2_2_1["API Python"]
    SUB2_2_2 --> SUB2_2_2_2["objetos"]
    SUB2_2_2 --> SUB2_2_2_3["ejecución"]
    SUB2_2_2 --> SUB2_2_2_4["validación"]
```


- [`legacy/paquete_python/paquete_python/parametros.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/paquete_python/parametros.py)

```python
self.declare_parameter('nombre_parametro', 'valor_por_defecto_py')
valor = self.get_parameter('nombre_parametro').value
self.get_logger().info(f"nombre_parametro = '{valor}'")
```

Ejecución con valor por defecto y con override desde CLI, capturas conservadas de la wiki anterior:

<p align="center">
  <img width="890" alt="Parámetro C++ por defecto" src="https://github.com/user-attachments/assets/b53d5405-7fba-4c6d-9d7d-cdc509d1f60e" />
</p>

<p align="center">
  <img width="890" alt="Parámetro C++ desde CLI" src="https://github.com/user-attachments/assets/472143c9-8088-46f3-a5e1-6f8fd85da92d" />
</p>

<p align="center">
  <img width="890" alt="Parámetro Python por defecto" src="https://github.com/user-attachments/assets/15823e9e-4dbf-4649-bae9-682d3efd1bfe" />
</p>

<p align="center">
  <img width="890" alt="Parámetro Python desde CLI" src="https://github.com/user-attachments/assets/c19be241-ddac-4675-af7a-1f33bfbcd16e" />
</p>

---


## 📝 Mini resumen del apartado 2

En este apartado se ha desarrollado **Declarar y leer parámetros**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **2.1. C++:** debe poder relacionarse con el objetivo general de **Declarar y leer parámetros** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **2.2. Python:** debe poder relacionarse con el objetivo general de **Declarar y leer parámetros** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="3-tipos-de-datos"></a>

# 3. Tipos de datos

## 📚 Bibliografía y enlaces de interés

- [Parameter API design](https://design.ros2.org/articles/ros_parameters.html) — Diseño del sistema de parámetros ROS 2.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    S3["3. Tipos de datos"]
    S3 --> S3_1["Concepto"]
    S3 --> S3_2["Configuración"]
    S3 --> S3_3["Ejecución"]
    S3 --> S3_4["Verificación"]
```
Los parámetros soportan tipos escalares y arrays definidos por ROS 2, entre ellos:

| Tipo conceptual | Ejemplo YAML |
|---|---|
| bool | `true` |
| integer | `789` |
| double | `-0.004` |
| string | `"robot"` |
| byte array | secuencia de bytes |
| bool array | `[true, false]` |
| integer array | `[1, 2, 3]` |
| double array | `[0.1, 0.2]` |
| string array | `["cam", "lidar"]` |

Los nombres pueden contener puntos para organizar parámetros lógicamente:

```yaml
controller.max.velocity: 0.5
controller.max.acceleration: 1.0
```

---


## 📝 Mini resumen del apartado 3

En este apartado se ha desarrollado **Tipos de datos**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="4-cli-de-parametros"></a>

# 4. CLI de parámetros

## 📚 Bibliografía y enlaces de interés

- [Understanding parameters](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Comandos `ros2 param`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    S4["4. CLI de parámetros"]
    S4 --> S4_1["Declaración"]
    S4 --> S4_2["Lectura"]
    S4 --> S4_3["Cambio"]
    S4 --> S4_4["Persistencia"]
```
```bash
ros2 param list
ros2 param get /nombre_parametros_python nombre_parametro
ros2 param set /nombre_parametros_python nombre_parametro hola
ros2 param describe /nombre_parametros_python nombre_parametro
ros2 param dump /nombre_parametros_python
```

Override al arrancar:

```bash
ros2 run paquete_python python_parametros --ros-args   -p nombre_parametro:=hola_desde_terminal
```

---


## 📝 Mini resumen del apartado 4

En este apartado se ha desarrollado **CLI de parámetros**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **list:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **show/info:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **invocar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **validar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="5-archivos-yaml"></a>

# 5. Archivos YAML

## 📚 Bibliografía y enlaces de interés

- [Using parameters in a class](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-Python.html) — Carga y uso de parámetros.
- [ROS 2 launch parameters](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html) — Uso de YAML desde launch.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    S5["5. Archivos YAML"]
    S5 --> S5_1["Concepto"]
    S5 --> S5_2["Configuración"]
    S5 --> S5_3["Ejecución"]
    S5 --> S5_4["Verificación"]
```
Los archivos de configuración del repositorio viven en `config/`:

<p align="center">
  <img width="150" alt="Directorio config en paquetes" src="https://github.com/user-attachments/assets/34469a86-684a-4a79-a036-afcdfa5e20c2" />
  <img width="150" alt="Archivo YAML dentro de config" src="https://github.com/user-attachments/assets/b5e5a148-7b6a-4b67-8915-5d2c206f15d4" />
</p>

Archivo real:

- [`legacy/paquete_python/config/params.yaml`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/config/params.yaml)

Estructura:

```yaml
nombre_parametros_python:
  ros__parameters:
    nombre_parametro: "hola_desde_yaml_cpp"
    numeros.parametro_uno: true
    numeros.parametro_dos: 789
    numeros.parametro_tres: -0.004
    array.numeros.parametro_dos: [7, 8, 9]
```

El primer nivel identifica el nodo al que se aplican los valores. Debajo de `ros__parameters` aparecen los parámetros.

Arrancar un nodo con archivo:

```bash
ros2 run paquete_python python_parametros --ros-args   --params-file src/paquete_python/config/params.yaml
```

Resultado de ejemplo conservado:

<p align="center">
  <img width="860" alt="Parámetro cargado desde YAML" src="https://github.com/user-attachments/assets/bb22df5d-c596-4ff5-b86c-02abec71e644" />
</p>

> [!CAUTION]
> El nombre del nodo en el YAML debe coincidir con el nodo efectivo, salvo que se utilicen comodines adecuados. Si Launch cambia el nombre del nodo, un YAML escrito para el nombre original puede dejar de aplicarse.

---


## 📝 Mini resumen del apartado 5

En este apartado se ha desarrollado **Archivos YAML**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **nodo/FQN:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **ros__parameters:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **valores:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **carga:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="6-descriptores"></a>

# 6. Descriptores

## 📚 Bibliografía y enlaces de interés

- [rcl_interfaces ParameterDescriptor](https://docs.ros.org/en/iron/p/rcl_interfaces/msg/ParameterDescriptor.html) — Metadatos y restricciones de parámetros.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    S6["6. Descriptores"]
    S6 --> S6_1["Concepto"]
    S6 --> S6_2["Configuración"]
    S6 --> S6_3["Ejecución"]
    S6 --> S6_4["Verificación"]
```
Un descriptor permite documentar un parámetro y añadir restricciones.

C++ conceptual:

```cpp
rcl_interfaces::msg::ParameterDescriptor descriptor;
descriptor.description = "Velocidad máxima del robot";
this->declare_parameter<double>("max_velocity", 0.5, descriptor);
```

Python conceptual:

```python
from rcl_interfaces.msg import ParameterDescriptor

descriptor = ParameterDescriptor(
    description='Velocidad máxima del robot')
self.declare_parameter('max_velocity', 0.5, descriptor)
```

El descriptor mejora `ros2 param describe` y hace el nodo más autocontenido.

---


## 📝 Mini resumen del apartado 6

En este apartado se ha desarrollado **Descriptores**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **tipo:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **rango:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **descripción:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **validación:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="7-cambios-dinamicos-y-callbacks"></a>

# 7. Cambios dinámicos y callbacks

## 📚 Bibliografía y enlaces de interés

- [Parameter callbacks rclcpp](https://docs.ros2.org/iron/api/rclcpp/classrclcpp_1_1Node.html) — API de callbacks de parámetros.
- [Parameter callbacks rclpy](https://docs.ros.org/en/iron/p/rclpy/rclpy.node.html) — API de callbacks de parámetros.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    S7["7. Cambios dinámicos y callbacks"]
    S7 --> S7_1["Concepto"]
    S7 --> S7_2["Configuración"]
    S7 --> S7_3["Ejecución"]
    S7 --> S7_4["Verificación"]
```
Si el comportamiento del nodo debe cambiar cuando un parámetro se modifica durante la ejecución, leerlo una sola vez en el constructor no es suficiente.

Flujo recomendado:

```text
ros2 param set
      ↓
callback de validación
      ↓
aceptar / rechazar
      ↓
actualizar estado interno
```

> **TODO — código futuro importante:** ejemplo C++ y Python que valide un rango de velocidad y actualice el comportamiento del nodo sin reiniciarlo.

---


## 📝 Mini resumen del apartado 7

En este apartado se ha desarrollado **Cambios dinámicos y callbacks**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **eventos:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **executor:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **callback groups:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **concurrencia:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="8-parametros-desde-launch"></a>

# 8. Parámetros desde Launch

## 📚 Bibliografía y enlaces de interés

- [Launch system](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Configuración de nodos desde archivos launch.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    S8["8. Parámetros desde Launch"]
    S8 --> S8_1["Declaración"]
    S8 --> S8_2["Lectura"]
    S8 --> S8_3["Cambio"]
    S8 --> S8_4["Persistencia"]
```
Python Launch:

```python
Node(
    package='paquete_python',
    executable='python_parametros',
    parameters=[{'nombre_parametro': 'valor_desde_launch'}],
)
```

También puede pasarse un archivo YAML. Se desarrolla en:

> [Archivo Launch → Parámetros](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch#6-parametros-y-remapping)

---


## 📝 Mini resumen del apartado 8

En este apartado se ha desarrollado **Parámetros desde Launch**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **declarar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **sustituir:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **aplicar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **verificar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="9-errores-habituales-y-mejoras-pendientes"></a>

# 9. Errores habituales y mejoras pendientes

## 📚 Bibliografía y enlaces de interés

- [ROS 2 parameter design](https://design.ros2.org/articles/ros_parameters.html) — Semántica de parámetros y servicios asociados.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    S9["9. Errores habituales y mejoras pendientes"]
    S9 --> S9_1["Síntoma"]
    S9 --> S9_2["Causa"]
    S9 --> S9_3["Diagnóstico"]
    S9 --> S9_4["Solución"]
```
| Problema | Motivo |
|---|---|
| `Parameter not declared` | el nodo no declaró el parámetro y no permite undeclared parameters |
| `ros2 param set` funciona pero la lógica no cambia | el programa leyó el valor solo al inicio |
| YAML parece ignorado | nombre/namespace del nodo no coincide o archivo no se instaló/encontró |
| tipo incorrecto | YAML/CLI no coincide con el tipo declarado |

> [!NOTE]
> **Mejora pendiente del repositorio:** `parametros.cpp` y `parametros.py` muestran correctamente declaración y lectura inicial, pero no enseñan modificación dinámica. La segunda fase añadirá un ejemplo con callback y validación.

---

<a id="continuacion"></a>

---

## 📝 Mini resumen del apartado 9

En este apartado se ha desarrollado **Errores habituales y mejoras pendientes**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="laboratorio-parametros-legacy"></a>


# 10. Laboratorio guiado — parámetros `legacy`

## 📚 Bibliografía y enlaces de interés

- [Parameters concept](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html)
- [Using parameters in C++](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-CPP.html)
- [Using parameters in Python](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-Python.html)

## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    DECL["Declare"] --> GET["Get"] --> USE["Usar"]
    YAML["YAML"] --> LOAD["Cargar"] --> DECL
    CLI["ros2 param"] --> SET["Cambiar"] --> USE
```

### C++ histórico

```cpp
#include "rclcpp/rclcpp.hpp"

class Clase_Nodo : public rclcpp::Node
{
    public:
        Clase_Nodo() : rclcpp::Node("nombre_parametros_cpp")
        {
            // Declarar parámetro (tipo, nombre, valor por defecto)
            this->declare_parameter<std::string>("nombre_parametro", "valor_por_defecto_cpp");

            // Obtener parámetro (decir tipo)
            std::string valor = this->get_parameter("nombre_parametro").as_string();

            // Mostrarlo
            RCLCPP_INFO(this->get_logger(), "nombre_parametro = '%s'", valor.c_str());
        }
    private:
};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv); 

    auto objeto_nodo = std::make_shared<Clase_Nodo>();
    rclcpp::spin(objeto_nodo);

    rclcpp::shutdown();
    return 0;
}
```

La secuencia es correcta como ejemplo mínimo: declarar → obtener → usar. En código nuevo conviene decidir si el parámetro puede cambiar, validar valores y usar descriptores cuando el contrato de configuración lo justifique.

### Python histórico

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

class Clase_Nodo(Node):

    def __init__(self):
        super().__init__("nombre_parametros_python")    
        
        # Declarar parámetro (nombre, valor por defecto)
        self.declare_parameter("nombre_parametro", "valor_por_defecto_py")

        # Obtener parámetro
        valor = self.get_parameter("nombre_parametro").value

        # Mostrarlo
        self.get_logger().info(f"nombre_parametro = '{valor}'")
        
def main(args=None):
    rclpy.init(args=args)
    
    objeto_nodo = Clase_Nodo()
    rclpy.spin(objeto_nodo)
    
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

`get_parameter(...).value` es cómodo para un ejemplo. En código complejo interesa conservar información de tipo y gestionar explícitamente parámetros no declarados o cambios dinámicos según la política del nodo.

### YAML histórico

```yaml
nombre_parametros_cpp:
  ros__parameters:
    nombre_parametro: "hola_desde_yaml_cpp"

    letras.parametro_uno: "bamboleiro"
    letras.parametro_dos: "%"

    numeros.parametro_uno: true
    numeros.parametro_dos: 4
    numeros.parametro_tres: 0.5

    array.palabras.parametro_uno: ["a", "b"]
    array.palabras.parametro_dos: ["hola", "bamboleiro"]
    array.numeros.parametro_uno: [true, false]
    array.numeros.parametro_dos: [1, 2, 3]
    array.numeros.parametro_tres: [0.1, 0.2]



nombre_parametros_python_c:
  ros__parameters:
    nombre_parametro: "hola_desde_yaml_python_c"

    letras.parametro_uno: "bamboleira"
    letras.parametro_dos: "$"

    numeros.parametro_uno: false
    numeros.parametro_dos: 72
    numeros.parametro_tres: 4.7

    array.palabras.parametro_uno:
      - "&" 
      - "H"
    array.palabras.parametro_dos:
      - "ADIOS"
      - "bamboleira"
    array.numeros.parametro_uno:
      - true
      - true
    array.numeros.parametro_dos:
      - 4
      - 5
      - 6
    array.numeros.parametro_tres: 
      - 8.8 
      - 9.9


/**:
  ros__parameters:
    nombre_parametro_conjunto: "olala"
```

Al revisar YAML recuerda que la jerarquía de nombres de nodo y `ros__parameters` es semántica: un nombre que no coincide con el nodo puede hacer que el archivo sea válido pero no configure el proceso esperado.

### ⚠️ Errores comunes

| Error | Causa | Corrección |
|---|---|---|
| parámetro YAML no se aplica | clave de nodo/FQN no coincide | comprobar nombre real con `ros2 node list` |
| cambiar parámetro no cambia comportamiento | el nodo lo leyó una sola vez | implementar callback o lectura en el punto adecuado |
| constante de código que debería variar entre despliegues | falta de diseño de configuración | convertirla en parámetro documentado |
| cualquier dato se convierte en parámetro | abuso del mecanismo | usar parámetros para configuración del nodo, no como bus de datos |

## 📝 Mini resumen del apartado 10

Los parámetros son parte de la interfaz operativa de un nodo. Deben documentarse con la misma claridad que topics o services.

## ➡️ Siguiente lectura recomendada

### [7. Archivo Launch →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch)

> [7. Archivo Launch](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
