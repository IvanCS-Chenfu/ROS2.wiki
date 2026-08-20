<a id="inicio"></a>

# Nodos

> Un nodo es una unidad de ejecución ROS 2 que participa en el **ROS graph** y puede crear publishers, subscribers, services, clients, actions, timers y parámetros.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Concepto | Node / ROS graph |
| APIs | `rclcpp::Node`, `rclpy.node.Node` |
| Ejemplos | `paquete_cpp/src/nodo.cpp`, `paquete_python/paquete_python/nodo.py` |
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
4. [Nodo C++ con rclcpp](#4-nodo-c-con-rclcpp)
5. [Nodo Python con rclpy](#5-nodo-python-con-rclpy)
6. [Callbacks, spin y executors](#6-callbacks-spin-y-executors)
7. [Timers y trabajo periódico](#7-timers-y-trabajo-periodico)
8. [Logging](#8-logging)
9. [Remapping básico](#9-remapping-basico)
10. [Inspección y errores habituales](#10-inspeccion-y-errores-habituales)

---

<a id="1-nodo-y-ros-graph"></a>

# 1. Nodo y ROS graph

## Bibliografía y enlaces de interés

- [Understanding ROS 2 nodes](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — Introducción oficial a nodos e introspección.
- [ROS graph concepts](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Descripción conceptual del nodo en ROS 2.

Un nodo suele representar una responsabilidad concreta: leer un sensor, estimar una pose, generar una trayectoria o controlar un actuador.

```mermaid
flowchart LR
    G[ROS graph]
    C[Nodo cámara]
    P[Nodo percepción]
    N[Nodo navegación]
    M[Nodo motores]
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

<a id="2-nombre-namespace-y-fqn"></a>

# 2. Nombre, namespace y FQN

## Bibliografía y enlaces de interés

- [Topic and service name mapping](https://design.ros2.org/articles/topic_and_service_names.html) — Reglas de nombres y resolución en ROS 2.
- [ROS 2 node CLI](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — Listado e información de nodos.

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

<a id="3-ciclo-basico-de-un-nodo"></a>

# 3. Ciclo básico de un nodo

## Bibliografía y enlaces de interés

- [rclcpp API](https://docs.ros2.org/iron/api/rclcpp/) — API C++ de ROS 2.
- [rclpy API](https://docs.ros.org/en/iron/p/rclpy/) — API Python de ROS 2.

Los ejemplos de esta wiki siguen el mismo ciclo conceptual:

```mermaid
flowchart LR
    A[Inicializar ROS 2] --> B[Crear nodo]
    B --> C[Crear entidades]
    C --> D[spin / executor]
    D --> E[Callbacks]
    E --> D
    D --> F[shutdown]
```

`init()` inicializa el contexto ROS 2; el objeto `Node` registra el nodo; `spin()` entrega al executor callbacks pendientes; `shutdown()` cierra el contexto.

---

<a id="4-nodo-c-con-rclcpp"></a>

# 4. Nodo C++ con `rclcpp`

## Bibliografía y enlaces de interés

- [Writing a simple C++ publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html) — Patrón oficial de nodo `rclcpp`.
- [rclcpp Node API](https://docs.ros2.org/iron/api/rclcpp/classrclcpp_1_1Node.html) — Referencia de `rclcpp::Node`.

Código completo del repositorio:

- [`paquete_cpp/src/nodo.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/nodo.cpp)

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

<a id="5-nodo-python-con-rclpy"></a>

# 5. Nodo Python con `rclpy`

## Bibliografía y enlaces de interés

- [Writing a simple Python publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) — Patrón oficial de `rclpy`.
- [rclpy Node](https://docs.ros.org/en/iron/p/rclpy/rclpy.node.html) — Referencia de `rclpy.node.Node`.

Código completo:

- [`paquete_python/paquete_python/nodo.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/nodo.py)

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

<a id="6-callbacks-spin-y-executors"></a>

# 6. Callbacks, `spin` y executors

## Bibliografía y enlaces de interés

- [Executors](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Executors.html) — Modelo de ejecución de callbacks en ROS 2.
- [rclcpp executors](https://docs.ros2.org/iron/api/rclcpp/classrclcpp_1_1Executor.html) — API de executors en C++.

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

<a id="7-timers-y-trabajo-periodico"></a>

# 7. Timers y trabajo periódico

## Bibliografía y enlaces de interés

- [rclpy timer API](https://docs.ros.org/en/iron/p/rclpy/rclpy.timer.html) — Timers en Python.
- [rclcpp create_wall_timer](https://docs.ros2.org/iron/api/rclcpp/) — Timers en C++.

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

<a id="8-logging"></a>

# 8. Logging

## Bibliografía y enlaces de interés

- [ROS 2 logging](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Logging.html) — Sistema de logging y niveles.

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

<a id="9-remapping-basico"></a>

# 9. Remapping básico

## Bibliografía y enlaces de interés

- [Static remapping](https://design.ros2.org/articles/static_remapping.html) — Diseño de remapping de nombres ROS 2.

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

<a id="10-inspeccion-y-errores-habituales"></a>

# 10. Inspección y errores habituales

## Bibliografía y enlaces de interés

- [Understanding nodes](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — Comandos `ros2 node`.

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

## ➡️ Continuación de la hoja

### [4. Interfaces y Tipos de Datos →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos)

> **Siguiente lectura recomendada:**  
> [4. Interfaces y Tipos de Datos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
