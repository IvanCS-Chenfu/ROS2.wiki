<a id="inicio"></a>

# Nodos

> Un nodo es una unidad de ejecución ROS 2 que participa en el **ROS graph** y puede crear publishers, subscribers, services, clients, actions, timers y parámetros.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Concepto | Node / ROS graph |
| APIs | `rclcpp::Node`, `rclpy.node.Node` |
| Ejemplos | `legacy/paquete_cpp/src/nodo.cpp`, `legacy/paquete_python/paquete_python/nodo.py` |
| Inspección | `ros2 node list`, `ros2 node info` |

---

## 🧭 Antes de leer esta página

- [Workspace y Paquete](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete) — cómo se crea e instala un ejecutable.
- [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp) — clases, herencia y `std::shared_ptr` si el ejemplo C++ resulta confuso.
- [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) — clases, `__init__`, `self` y herencia si el ejemplo Python resulta confuso.

---

<a id="indice"></a>

## 📑 Índice

1. [Nodo y ROS graph](#1-nodo-y-ros-graph)
2. [Nombre, namespace y FQN](#2-nombre-namespace-y-fqn)
3. [Ciclo básico de un nodo](#3-ciclo-basico-de-un-nodo)
4. [Nodo C++ con `rclcpp`](#4-nodo-c-con-rclcpp)
5. [Nodo Python con `rclpy`](#5-nodo-python-con-rclpy)
6. [Callbacks, `spin` y executors](#6-callbacks-spin-y-executors)
7. [Timers y trabajo periódico](#7-timers-y-trabajo-periodico)
8. [Logging](#8-logging)
9. [Remapping básico](#9-remapping-basico)
10. [Inspección y errores habituales](#10-inspeccion-y-errores-habituales)
11. [Laboratorio guiado — nodos del código `legacy`](#laboratorio-legacy-nodos)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    H["Nodos"]
    H --> A1["1. Nodo y ROS graph"]
    click A1 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#1-nodo-y-ros-graph" "Ir a 1"
    H --> A2["2. Nombre, namespace y FQN"]
    click A2 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#2-nombre-namespace-y-fqn" "Ir a 2"
    H --> A3["3. Ciclo básico de un nodo"]
    click A3 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#3-ciclo-basico-de-un-nodo" "Ir a 3"
    H --> A4["4. Nodo C++ con `rclcpp`"]
    click A4 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#4-nodo-c-con-rclcpp" "Ir a 4"
    H --> A5["5. Nodo Python con `rclpy`"]
    click A5 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#5-nodo-python-con-rclpy" "Ir a 5"
    H --> A6["6. Callbacks, `spin` y executors"]
    click A6 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#6-callbacks-spin-y-executors" "Ir a 6"
    H --> A7["7. Timers y trabajo periódico"]
    click A7 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#7-timers-y-trabajo-periodico" "Ir a 7"
    H --> A8["8. Logging"]
    click A8 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#8-logging" "Ir a 8"
    H --> A9["9. Remapping básico"]
    click A9 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#9-remapping-basico" "Ir a 9"
    H --> A10["10. Inspección y errores habituales"]
    click A10 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#10-inspeccion-y-errores-habituales" "Ir a 10"
    H --> A11["11. Laboratorio guiado — nodos del código `legacy`"]
    click A11 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#laboratorio-legacy-nodos" "Ir a 11"
```
---


<a id="1-nodo-y-ros-graph"></a>

# 1. Nodo y ROS graph

## 📚 Bibliografía y enlaces de interés

- [Understanding ROS 2 nodes](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — Introducción oficial a nodos e introspección.
- [ROS graph concepts](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Descripción conceptual del nodo en ROS 2.


- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    S1["1. Nodo y ROS graph"]
    S1 --> S1_1["Nombre"]
    S1 --> S1_2["Interfaces"]
    S1 --> S1_3["Callbacks"]
    S1 --> S1_4["Executor"]
```
Un nodo suele representar una responsabilidad concreta: leer un sensor, estimar una pose, generar una trayectoria o controlar un actuador.

```mermaid
flowchart LR
    G["ROS graph"]
    C["Nodo cámara"]
    P["Nodo percepción"]
    N["Nodo navegación"]
    M["Nodo motores"]
    G --> C
    G --> P
    G --> N
    G --> M
    C -->|topic| P
    P -->|topic| N
    N -->|topic| M
```

Un nodo no tiene que usar todos los mecanismos ROS 2. Puede, por ejemplo, publicar un topic y ofrecer un servicio al mismo tiempo.

---


## 📝 Mini resumen del apartado 1

En este apartado se ha desarrollado **Nodo y ROS graph**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="2-nombre-namespace-y-fqn"></a>

# 2. Nombre, namespace y FQN

## 📚 Bibliografía y enlaces de interés

- [Topic and service name mapping](https://design.ros2.org/articles/topic_and_service_names.html) — Reglas de nombres y resolución en ROS 2.
- [ROS 2 node CLI](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — Listado e información de nodos.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    S2["2. Nombre, namespace y FQN"]
    S2 --> S2_1["Concepto"]
    S2 --> S2_2["Configuración"]
    S2 --> S2_3["Ejecución"]
    S2 --> S2_4["Verificación"]
```
Un nodo tiene un nombre y puede pertenecer a un namespace.

```text
nombre:     camera
namespace:  /robot1
FQN:        /robot1/camera
```

El **Fully Qualified Name** identifica al nodo de forma completa.

Namespaces son útiles para instanciar sistemas repetidos:

```text
/robot1/camera
/robot1/controller
/robot2/camera
/robot2/controller
```

---


## 📝 Mini resumen del apartado 2

En este apartado se ha desarrollado **Nombre, namespace y FQN**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **nombre:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **namespace:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **FQN:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **resolución:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="3-ciclo-basico-de-un-nodo"></a>

# 3. Ciclo básico de un nodo

## 📚 Bibliografía y enlaces de interés

- [rclcpp API](https://docs.ros2.org/iron/api/rclcpp/) — API C++ de ROS 2.
- [rclpy API](https://docs.ros.org/en/iron/p/rclpy/) — API Python de ROS 2.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    S3["3. Ciclo básico de un nodo"]
    S3 --> S3_1["Inicializar ROS 2"]
    S3 --> S3_2["Construir nodo"]
    S3 --> S3_3["Procesar callbacks"]
    S3 --> S3_4["Cerrar contexto"]
```
Los ejemplos de esta wiki siguen el mismo ciclo conceptual:

```mermaid
flowchart LR
    A["Inicializar ROS 2"] --> B["Crear nodo"]
    B --> C["Crear entidades"]
    C --> D["spin / executor"]
    D --> E["Callbacks"]
    E --> D
    D --> F["shutdown"]
```

`init()` inicializa el contexto ROS 2; el objeto `Node` registra el nodo; `spin()` entrega al executor callbacks pendientes; `shutdown()` cierra el contexto.

---


## 📝 Mini resumen del apartado 3

En este apartado se ha desarrollado **Ciclo básico de un nodo**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **init:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **construcción:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **spin:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **shutdown:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="4-nodo-c-con-rclcpp"></a>

# 4. Nodo C++ con `rclcpp`

## 📚 Bibliografía y enlaces de interés

- [Writing a simple C++ publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html) — Patrón oficial de nodo `rclcpp`.
- [rclcpp Node API](https://docs.ros2.org/iron/api/rclcpp/classrclcpp_1_1Node.html) — Referencia de `rclcpp::Node`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    S4["4. Nodo C++ con `rclcpp`"]
    S4 --> S4_1["Nombre"]
    S4 --> S4_2["Interfaces"]
    S4 --> S4_3["Callbacks"]
    S4 --> S4_4["Executor"]
```
Código completo del repositorio:

- [`legacy/paquete_cpp/src/nodo.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/src/nodo.cpp)

Fragmento principal:

```cpp
#include "rclcpp/rclcpp.hpp"

class Clase_Nodo : public rclcpp::Node
{
public:
    Clase_Nodo()
    : rclcpp::Node("nombre_nodo_cpp")
    {
        RCLCPP_INFO(this->get_logger(), "Nodo iniciado");
    }
};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);
    auto nodo = std::make_shared<Clase_Nodo>();
    rclcpp::spin(nodo);
    rclcpp::shutdown();
    return 0;
}
```

### Qué es ROS 2 y qué es C++

- `rclcpp::Node`, `rclcpp::init`, `rclcpp::spin` y `RCLCPP_INFO` son conceptos/API de **ROS 2**.
- `class`, herencia, `std::make_shared` y `auto` son conceptos de **C++**; consulta [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp) para estudiarlos en profundidad.

Para que `ros2 run` encuentre el ejecutable, el paquete CMake debe instalarlo. Esa parte pertenece a [Workspace y Paquete → ament_cmake](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#5-paquete-c-con-ament-cmake).

---


## 📝 Mini resumen del apartado 4

En este apartado se ha desarrollado **Nodo C++ con `rclcpp`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **rclcpp::Node:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **constructor:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **shared_ptr:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **executor:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="5-nodo-python-con-rclpy"></a>

# 5. Nodo Python con `rclpy`

## 📚 Bibliografía y enlaces de interés

- [Writing a simple Python publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) — Patrón oficial de `rclpy`.
- [rclpy Node](https://docs.ros.org/en/iron/p/rclpy/rclpy.node.html) — Referencia de `rclpy.node.Node`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    S5["5. Nodo Python con `rclpy`"]
    S5 --> S5_1["Nombre"]
    S5 --> S5_2["Interfaces"]
    S5 --> S5_3["Callbacks"]
    S5 --> S5_4["Executor"]
```
Código completo:

- [`legacy/paquete_python/paquete_python/nodo.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/paquete_python/nodo.py)

```python
import rclpy
from rclpy.node import Node

class Clase_Nodo(Node):
    def __init__(self):
        super().__init__('nombre_nodo_python')
        self.get_logger().info('Nodo iniciado')

def main(args=None):
    rclpy.init(args=args)
    nodo = Clase_Nodo()
    rclpy.spin(nodo)
    rclpy.shutdown()
```

- `Node`, `rclpy.init`, `rclpy.spin` y `get_logger()` pertenecen a ROS 2.
- `class`, `__init__`, `self` y `super()` pertenecen a Python; consulta [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python).

### Ejecución directa y permisos

Los scripts instalados mediante `console_scripts` no necesitan que el usuario gestione manualmente el bit ejecutable del archivo fuente para usar `ros2 run`. Si se ejecuta un `.py` directamente como programa (`./nodo.py`), sí intervienen shebang y permisos de Linux.

Se conservan las capturas originales como referencia histórica:

<p align="center">
  <img width="110" alt="Script sin bit ejecutable" src="https://github.com/user-attachments/assets/8de79837-9dc5-43ea-afa8-735efc2af24e" />
  <img width="110" alt="Script con bit ejecutable" src="https://github.com/user-attachments/assets/293eace9-0f44-4341-beae-944375532fc3" />
</p>

> Para permisos, `chmod` y shebang consulta [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux). No son conceptos propios de ROS 2.

---


## 📝 Mini resumen del apartado 5

En este apartado se ha desarrollado **Nodo Python con `rclpy`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **rclpy.init:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Node:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **spin:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **shutdown:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="6-callbacks-spin-y-executors"></a>

# 6. Callbacks, `spin` y executors

## 📚 Bibliografía y enlaces de interés

- [Executors](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Executors.html) — Modelo de ejecución de callbacks en ROS 2.
- [rclcpp executors](https://docs.ros2.org/iron/api/rclcpp/classrclcpp_1_1Executor.html) — API de executors en C++.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    S6["6. Callbacks, `spin` y executors"]
    S6 --> S6_1["Concepto"]
    S6 --> S6_2["Configuración"]
    S6 --> S6_3["Ejecución"]
    S6 --> S6_4["Verificación"]
```
Un callback es una función que ROS 2 ejecuta cuando ocurre un evento: llega un mensaje, entra una petición de servicio, vence un timer, etc.

`spin()` no significa “hacer un bucle vacío”. Entrega el nodo a un **executor**, que espera trabajo disponible y ejecuta callbacks.

```text
mensaje llega ─┐
timer vence ───┼──> executor ──> callback correspondiente
servicio llega ┘
```

En aplicaciones sencillas se usa un executor monohilo. En sistemas con callbacks largos o necesidades de concurrencia aparecen `MultiThreadedExecutor` y **callback groups**.

> [!NOTE]
> Esta wiki introduce executors para entender bloqueos y callbacks, pero la programación concurrente de C++/Python se estudia en las wikis de programación.

---


## 📝 Mini resumen del apartado 6

En este apartado se ha desarrollado **Callbacks, `spin` y executors**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **eventos:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **executor:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **callback groups:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **concurrencia:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="7-timers-y-trabajo-periodico"></a>

# 7. Timers y trabajo periódico

## 📚 Bibliografía y enlaces de interés

- [rclpy timer API](https://docs.ros.org/en/iron/p/rclpy/rclpy.timer.html) — Timers en Python.
- [rclcpp create_wall_timer](https://docs.ros2.org/iron/api/rclcpp/) — Timers en C++.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    S7["7. Timers y trabajo periódico"]
    S7 --> S7_1["Concepto"]
    S7 --> S7_2["Configuración"]
    S7 --> S7_3["Ejecución"]
    S7 --> S7_4["Verificación"]
```
Muchos nodos necesitan ejecutar trabajo con una frecuencia aproximada.

Python:

```python
self.timer = self.create_timer(0.5, self.callback_timer)
```

C++:

```cpp
objeto_timer = this->create_wall_timer(
    500ms,
    std::bind(&Clase_Nodo::callback_timer, this)
);
```

Esto no “duerme” el nodo: registra un evento periódico que el executor procesará.

---


## 📝 Mini resumen del apartado 7

En este apartado se ha desarrollado **Timers y trabajo periódico**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **periodo:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **callback:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **executor:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **carga:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="8-logging"></a>

# 8. Logging

## 📚 Bibliografía y enlaces de interés

- [ROS 2 logging](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Logging.html) — Sistema de logging y niveles.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    S8["8. Logging"]
    S8 --> S8_1["Concepto"]
    S8 --> S8_2["Configuración"]
    S8 --> S8_3["Ejecución"]
    S8 --> S8_4["Verificación"]
```
Python:

```python
self.get_logger().info('Mensaje')
self.get_logger().warn('Aviso')
self.get_logger().error('Error')
```

C++:

```cpp
RCLCPP_INFO(this->get_logger(), "Mensaje");
RCLCPP_WARN(this->get_logger(), "Aviso");
RCLCPP_ERROR(this->get_logger(), "Error");
```

Usar logging de ROS 2 es preferible a `print()`/`std::cout` para mensajes operativos porque conserva nombre de logger, nivel y opciones de configuración.

---


## 📝 Mini resumen del apartado 8

En este apartado se ha desarrollado **Logging**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **logger:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **severidad:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **formato:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **diagnóstico:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="9-remapping-basico"></a>

# 9. Remapping básico

## 📚 Bibliografía y enlaces de interés

- [Static remapping](https://design.ros2.org/articles/static_remapping.html) — Diseño de remapping de nombres ROS 2.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    S9["9. Remapping básico"]
    S9 --> S9_1["Concepto"]
    S9 --> S9_2["Configuración"]
    S9 --> S9_3["Ejecución"]
    S9 --> S9_4["Verificación"]
```
Un nodo puede diseñarse con un nombre genérico y adaptarse al ejecutarlo.

Cambiar nombre:

```bash
ros2 run paquete_cpp cpp_node --ros-args -r __node:=mi_nodo
```

Cambiar namespace:

```bash
ros2 run paquete_cpp cpp_node --ros-args -r __ns:=/robot1
```

El remapping de topics se estudia en [Comunicación](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2) y su uso dentro de sistemas grandes en [Archivo Launch](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch).

---


## 📝 Mini resumen del apartado 9

En este apartado se ha desarrollado **Remapping básico**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **nombre original:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **regla:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **nombre resuelto:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **verificación:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="10-inspeccion-y-errores-habituales"></a>

# 10. Inspección y errores habituales

## 📚 Bibliografía y enlaces de interés

- [Understanding nodes](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — Comandos `ros2 node`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    S10["10. Inspección y errores habituales"]
    S10 --> S10_1["Síntoma"]
    S10 --> S10_2["Causa"]
    S10 --> S10_3["Diagnóstico"]
    S10 --> S10_4["Solución"]
```
```bash
ros2 node list
ros2 node info /nombre_nodo_cpp
```

| Problema | Explicación |
|---|---|
| el proceso está vivo pero no aparece | puede no haberse inicializado correctamente ROS 2 o existir un problema de discovery |
| hay dos nodos con el mismo nombre | el grafo puede contener nombres duplicados; evita depender de que el nombre sea único si no lo garantizas |
| un callback bloquea todo | executor monohilo + callback largo/bloqueante |
| el nodo no aparece en `ros2 run` | problema de instalación del ejecutable, no del objeto `Node` |

> **TODO — imagen futura:** diagrama de un nodo mostrando todas sus entidades internas (publisher, subscription, service, client, timer y parameter) alrededor del executor.

> **TODO — vídeo opcional:** ejecutar un nodo, renombrarlo y moverlo a un namespace mientras se inspecciona con `ros2 node list/info` y `rqt_graph`.

---

<a id="continuacion"></a>

---

## 📝 Mini resumen del apartado 10

En este apartado se ha desarrollado **Inspección y errores habituales**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="laboratorio-legacy-nodos"></a>


# 11. Laboratorio guiado — nodos del código `legacy`

## 📚 Bibliografía y enlaces de interés

- [Writing a simple publisher/subscriber C++ — contexto de `rclcpp`](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html)
- [Writing a simple publisher/subscriber Python — contexto de `rclpy`](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)
- [Understanding nodes](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html)

## 🧠 Mapa del apartado 11

```mermaid
flowchart LR
    INIT["init"] --> OBJ["Construir Node"] --> SPIN["spin / executor"] --> CB["Callbacks"] --> SHUT["shutdown"]
```

El repositorio antiguo se conservará en `legacy/`. Estos dos nodos mínimos son útiles para aislar la estructura común de `rclcpp` y `rclpy`.

### C++ histórico

```cpp
#include "rclcpp/rclcpp.hpp"

class Clase_Nodo : public rclcpp::Node      // Clase que creamos heredando una clase de rclcpp
{
    public:
        Clase_Nodo() : rclcpp::Node("nombre_nodo_cpp")      // Aquí insertamos el nombre del nodo
        {
            RCLCPP_INFO(this->get_logger(), "Bamboleirlo");
            // Inicializar Variables
        }
    private:
        // Funciones Implementables
};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);       // Inicia ROS2

    auto objeto_nodo = std::make_shared<Clase_Nodo>();    // Creamos el objeto del Nodo
    rclcpp::spin(objeto_nodo);    // Hace  que al llamar al nodo en la terminal, este no se cierre a menos que se pulse ctr+c

    rclcpp::shutdown();             // Cierra ROS2
    return 0;
}
```

Lectura paso a paso:

1. `rclcpp::init(argc, argv)` inicializa el contexto ROS y procesa argumentos ROS.
2. La clase hereda de `rclcpp::Node`; el constructor base asigna nombre.
3. `std::make_shared` crea el objeto y satisface el patrón de ownership usado habitualmente por `rclcpp::spin`.
4. `spin` entrega el nodo a un executor que procesa trabajo hasta que se interrumpe.
5. `shutdown` inicia el cierre del contexto.

> **Mejora futura:** `rclcpp::shutdown()` debe ejecutarse de forma robusta incluso si aparecen excepciones; el ejemplo didáctico puede evolucionar a una estructura con manejo de errores.

### Python histórico

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

class Clase_Nodo(Node):             # Clase que creamos heredando una clase de rclpy

    def __init__(self):
        super().__init__("nombre_nodo_python")     # Aquí insertamos el nombre del nodo
        
        self.get_logger().info("Bamboleiro")

def main(args=None):
    rclpy.init(args=args)       # Inicia ROS2
    
    objeto_nodo = Clase_Nodo()  # Creamos el objeto del Nodo
    rclpy.spin(objeto_nodo)     # Hace  que al llamar al nodo en la terminal, este no se cierre a menos que se pulse ctr+c
    
    rclpy.shutdown()            # Cierra ROS2

if __name__ == '__main__':
    main()
```

La misma secuencia aparece de forma más directa: `init` → construir → `spin` → `shutdown`. El shebang solo importa para ejecución directa; cuando el ejecutable se instala mediante `console_scripts`, `ros2 run` no depende de que el archivo fuente se ejecute manualmente como `./nodo.py`.

### ⚠️ Errores comunes

| Error | Aclaración |
|---|---|
| pensar que `spin` “mantiene abierto” el programa únicamente | su función esencial es procesar callbacks mediante un executor |
| confundir nombre de archivo, ejecutable y nombre de nodo | son identificadores distintos |
| asumir que un nodo tiene que ser una clase | es un patrón común, no la definición conceptual de nodo |
| usar nombres genéricos en sistemas grandes | planificar namespaces y FQN desde el diseño |

## 📝 Mini resumen del apartado 11

Los ejemplos mínimos son valiosos porque muestran el esqueleto de ejecución. El resto de mecanismos —publishers, services, actions, timers— se añaden sobre ese ciclo de nodo + executor.

## ➡️ Siguiente lectura recomendada

### [4. Interfaces y Tipos de Datos →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos)

> [4. Interfaces y Tipos de Datos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
