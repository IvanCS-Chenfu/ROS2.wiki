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

1. [Qué es un parámetro](#1-que-es-un-parametro)
2. [Declarar y leer parámetros](#2-declarar-y-leer-parametros)
3. [Tipos de datos](#3-tipos-de-datos)
4. [CLI de parámetros](#4-cli-de-parametros)
5. [Archivos YAML](#5-archivos-yaml)
6. [Descriptores](#6-descriptores)
7. [Cambios dinámicos y callbacks](#7-cambios-dinamicos-y-callbacks)
8. [Parámetros desde Launch](#8-parametros-desde-launch)
9. [Errores habituales y mejoras pendientes](#9-errores-habituales-y-mejoras-pendientes)

---

<a id="1-que-es-un-parametro"></a>

# 1. ¿Qué es un parámetro?

## Bibliografía y enlaces de interés

- [Understanding ROS 2 parameters](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Introducción y CLI.
- [About parameters](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Modelo conceptual de parámetros.

Un parámetro pertenece a un nodo y se identifica por un nombre. Ejemplos reales en un robot:

```text
camera.frame_rate = 30
controller.max_velocity = 0.6
planner.allow_reverse = true
robot_name = "robot_1"
```

No son variables globales del grafo. El cliente de parámetros consulta/modifica valores a través de los servicios de parámetros expuestos por el nodo.

---

<a id="2-declarar-y-leer-parametros"></a>

# 2. Declarar y leer parámetros

## Bibliografía y enlaces de interés

- [Using parameters in a class C++](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-CPP.html) — Ejemplo de parámetros con `rclcpp`.
- [Using parameters in a class Python](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-Python.html) — Ejemplo de parámetros con `rclpy`.

<a id="2-1-cpp"></a>

## 2.1. C++

Código completo:

- [`paquete_cpp/src/parametros.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/parametros.cpp)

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

- [`paquete_python/paquete_python/parametros.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/parametros.py)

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

<a id="3-tipos-de-datos"></a>

# 3. Tipos de datos

## Bibliografía y enlaces de interés

- [Parameter API design](https://design.ros2.org/articles/ros_parameters.html) — Diseño del sistema de parámetros ROS 2.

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

<a id="4-cli-de-parametros"></a>

# 4. CLI de parámetros

## Bibliografía y enlaces de interés

- [Understanding parameters](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Comandos `ros2 param`.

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

<a id="5-archivos-yaml"></a>

# 5. Archivos YAML

## Bibliografía y enlaces de interés

- [Using parameters in a class](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-Python.html) — Carga y uso de parámetros.
- [ROS 2 launch parameters](https://docs.ros.org/en/iron/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html) — Uso de YAML desde launch.

Los archivos de configuración del repositorio viven en `config/`:

<p align="center">
  <img width="150" alt="Directorio config en paquetes" src="https://github.com/user-attachments/assets/34469a86-684a-4a79-a036-afcdfa5e20c2" />
  <img width="150" alt="Archivo YAML dentro de config" src="https://github.com/user-attachments/assets/b5e5a148-7b6a-4b67-8915-5d2c206f15d4" />
</p>

Archivo real:

- [`paquete_python/config/params.yaml`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/config/params.yaml)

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

<a id="6-descriptores"></a>

# 6. Descriptores

## Bibliografía y enlaces de interés

- [rcl_interfaces ParameterDescriptor](https://docs.ros.org/en/iron/p/rcl_interfaces/msg/ParameterDescriptor.html) — Metadatos y restricciones de parámetros.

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

<a id="7-cambios-dinamicos-y-callbacks"></a>

# 7. Cambios dinámicos y callbacks

## Bibliografía y enlaces de interés

- [Parameter callbacks rclcpp](https://docs.ros2.org/iron/api/rclcpp/classrclcpp_1_1Node.html) — API de callbacks de parámetros.
- [Parameter callbacks rclpy](https://docs.ros.org/en/iron/p/rclpy/rclpy.node.html) — API de callbacks de parámetros.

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

<a id="8-parametros-desde-launch"></a>

# 8. Parámetros desde Launch

## Bibliografía y enlaces de interés

- [Launch system](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Configuración de nodos desde archivos launch.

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

<a id="9-errores-habituales-y-mejoras-pendientes"></a>

# 9. Errores habituales y mejoras pendientes

## Bibliografía y enlaces de interés

- [ROS 2 parameter design](https://design.ros2.org/articles/ros_parameters.html) — Semántica de parámetros y servicios asociados.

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

## ➡️ Continuación de la hoja

### [7. Archivo Launch →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch)

> **Siguiente lectura recomendada:**  
> [7. Archivo Launch](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
