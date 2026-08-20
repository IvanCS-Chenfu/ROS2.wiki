<a id="inicio"></a>

# Interfaces y Tipos de Datos

> Las interfaces definen **la estructura de la información** que intercambian los nodos. ROS 2 utiliza mensajes (`.msg`), servicios (`.srv`) y acciones (`.action`), además de numerosos tipos estándar reutilizables.

---

## 📌 Ficha rápida

| Tipo | Extensión | Mecanismo principal |
|---|---|---|
| Message | `.msg` | Topics |
| Service | `.srv` | Service / Client |
| Action | `.action` | Action Server / Client |
| Ejemplos estándar | `geometry_msgs`, `sensor_msgs`, `nav_msgs` | múltiples |

---

## 🧭 Antes de leer esta página

- [Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos) — quién crea y utiliza las interfaces.
- [Workspace y Paquete](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete) — cómo se construyen paquetes y dependencias.

---

<a id="indice"></a>

## 📑 Índice

1. [Qué es una interfaz](#1-que-es-una-interfaz)
2. [Mensajes .msg](#2-mensajes-msg)
3. [Tipos y campos](#3-tipos-y-campos)
4. [Interfaces estándar](#4-interfaces-estandar)
5. [Interfaces personalizadas](#5-interfaces-personalizadas)
6. [Servicios .srv](#6-servicios-srv)
7. [Acciones .action](#7-acciones-action)
8. [Generación de interfaces](#8-generacion-de-interfaces)
9. [Inspección desde terminal](#9-inspeccion-desde-terminal)
10. [Errores habituales](#10-errores-habituales)

---

<a id="1-que-es-una-interfaz"></a>

# 1. ¿Qué es una interfaz?

## Bibliografía y enlaces de interés

- [About ROS 2 interfaces](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Conceptos de mensajes, servicios y acciones.
- [Custom interfaces tutorial](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Creación de interfaces personalizadas.

Una interfaz es un contrato de datos. Si un publisher publica `geometry_msgs/msg/Twist`, sus subscribers deben conocer esa misma estructura.

```mermaid
flowchart LR
    MSG[.msg] --> TOP[Topic]
    SRV[.srv] --> S[Service]
    ACT[.action] --> A[Action]
    TOP --> M[flujo de mensajes]
    S --> RR[request / response]
    A --> GFR[goal / feedback / result]
```

La interfaz **no es el nodo** y **no contiene la lógica del robot**; solo define qué datos pueden viajar.

---

<a id="2-mensajes-msg"></a>

# 2. Mensajes `.msg`

## Bibliografía y enlaces de interés

- [Understanding topics](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) — Relación entre topic y tipo de mensaje.
- [Common interfaces repository](https://github.com/ros2/common_interfaces) — Definiciones estándar de mensajes comunes.

Un `.msg` contiene una lista de campos. Ejemplo conceptual:

```text
float64 temperatura
bool valido
string sensor_id
```

ROS 2 genera automáticamente código para utilizar esa estructura desde los lenguajes soportados.

---

<a id="3-tipos-y-campos"></a>

# 3. Tipos y campos

## Bibliografía y enlaces de interés

- [Interface definition format](https://design.ros2.org/articles/idl_interface_definition.html) — Modelo de definición de interfaces ROS 2/IDL.

Entre los tipos habituales aparecen:

```text
bool
int8 / uint8 / int16 / ...
float32 / float64
string
T[]              # secuencia
T[N]             # array fijo
otro_paquete/Tipo
```

También pueden existir campos cuyo tipo sea otro mensaje completo. Por ejemplo `geometry_msgs/msg/Twist` contiene dos `Vector3`.

---

<a id="4-interfaces-estandar"></a>

# 4. Interfaces estándar

## Bibliografía y enlaces de interés

- [common_interfaces](https://github.com/ros2/common_interfaces) — Colección oficial de interfaces reutilizables.
- [geometry_msgs](https://docs.ros.org/en/iron/p/geometry_msgs/) — Mensajes geométricos de ROS 2 Iron.
- [sensor_msgs](https://docs.ros.org/en/iron/p/sensor_msgs/) — Mensajes habituales de sensores.
- [nav_msgs](https://docs.ros.org/en/iron/p/nav_msgs/) — Mensajes habituales de navegación.

No conviene crear una interfaz propia si ya existe una interfaz estándar con la semántica adecuada.

| Paquete | Ejemplos | Uso habitual |
|---|---|---|
| `std_msgs` | `String`, `Bool`, `Float64` | tipos sencillos / composición |
| `geometry_msgs` | `Twist`, `Pose`, `TransformStamped` | geometría, velocidad y TF |
| `sensor_msgs` | `Image`, `LaserScan`, `Imu`, `JointState` | sensores |
| `nav_msgs` | `Odometry`, `Path`, `OccupancyGrid` | navegación |
| `builtin_interfaces` | `Time`, `Duration` | tiempo y duración |

<a id="4-1-twist"></a>

## 4.1. `geometry_msgs/msg/Twist`

La estructura puede inspeccionarse con:

```bash
ros2 interface show geometry_msgs/msg/Twist
```

<p align="center">
  <img width="650" alt="Salida de ros2 interface show para Twist" src="https://github.com/user-attachments/assets/e2fdc8dc-441e-4727-a345-1128679f53fa" />
</p>

Conceptualmente:

```text
Twist
├── Vector3 linear
│   ├── x
│   ├── y
│   └── z
└── Vector3 angular
    ├── x
    ├── y
    └── z
```

C++:

```cpp
#include <geometry_msgs/msg/twist.hpp>
geometry_msgs::msg::Twist msg;
msg.linear.x = 1.0;
```

Python:

```python
from geometry_msgs.msg import Twist
msg = Twist()
msg.linear.x = 1.0
```

> **Idea importante:** importar o incluir la clase es sintaxis del lenguaje; el significado de `Twist` y sus campos pertenece a ROS 2.

---

<a id="5-interfaces-personalizadas"></a>

# 5. Interfaces personalizadas

## Bibliografía y enlaces de interés

- [Custom interfaces — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Creación y uso de mensajes/servicios propios.
- [rosidl](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Sistema de generación de interfaces.

Se crean cuando los datos del proyecto no encajan en interfaces estándar o cuando se necesita un contrato específico de aplicación.

El repositorio contiene:

- [`interfaces_paquete_python/srv/VarServicio.srv`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/srv/VarServicio.srv)
- [`interfaces_paquete_python/action/VarAction.action`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/action/VarAction.action)

> [!TIP]
> Si una interfaz es compartida por varios paquetes y lenguajes, un paquete dedicado de interfaces evita acoplarla innecesariamente a un nodo concreto.

---

<a id="6-servicios-srv"></a>

# 6. Servicios `.srv`

## Bibliografía y enlaces de interés

- [Understanding services](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html) — Modelo request/response.

Un `.srv` separa **Request** y **Response** con `---`.

Interfaz real del repositorio:

```text
int64 a
geometry_msgs/Twist twist
---
float64 media_twist
geometry_msgs/Twist new_twist
```

Interpretación:

```mermaid
flowchart LR
    C[Client] -->|a + Twist| S[Service]
    S -->|media_twist + new_twist| C
```

El funcionamiento de servidor y cliente se estudia en [Comunicación → Servicios y clientes](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#4-servicios-y-clientes).

---

<a id="7-acciones-action"></a>

# 7. Acciones `.action`

## Bibliografía y enlaces de interés

- [Understanding actions](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) — Modelo Goal/Result/Feedback.
- [Actions concept](https://docs.ros.org/en/iron/Concepts/Basic/About-Actions.html) — Arquitectura de acciones ROS 2.

Un `.action` tiene **tres** bloques:

```text
# Goal
int32 a
int32 b
---
# Result
float64[] valores
---
# Feedback
geometry_msgs/Vector3 entre
```

```mermaid
flowchart LR
    C[Action Client] -->|Goal a,b| S[Action Server]
    S -->|Feedback entre| C
    S -->|Result valores| C
```

El control de goal, feedback, resultado y cancelación se estudia en [Comunicación → Acciones](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#5-acciones).

---

<a id="8-generacion-de-interfaces"></a>

# 8. Generación de interfaces

## Bibliografía y enlaces de interés

- [Custom interfaces tutorial](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Configuración de `rosidl_default_generators`.

En un paquete `ament_cmake` se localizan generadores y dependencias:

```cmake
find_package(rosidl_default_generators REQUIRED)
find_package(geometry_msgs REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "srv/VarServicio.srv"
  "action/VarAction.action"
  DEPENDENCIES geometry_msgs
)
```

En `package.xml` se declaran las dependencias de build/runtime correspondientes.

> [!NOTE]
> El repositorio actual define las mismas interfaces tanto en `interfaces_paquete_python` como en `paquete_cpp`. Se mantendrá documentado porque existe, pero está marcado para revisar y decidir un único paquete canónico de interfaces.

---

<a id="9-inspeccion-desde-terminal"></a>

# 9. Inspección desde terminal

## Bibliografía y enlaces de interés

- [ROS 2 CLI tools](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Herramientas de introspección de interfaces.

```bash
ros2 interface list
ros2 interface packages
ros2 interface package geometry_msgs
ros2 interface show geometry_msgs/msg/Twist
ros2 interface show interfaces_paquete_python/srv/VarServicio
ros2 interface show interfaces_paquete_python/action/VarAction
```

La referencia completa de comandos vive en [Herramientas e Inspección](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion).

---

<a id="10-errores-habituales"></a>

# 10. Errores habituales

## Bibliografía y enlaces de interés

- [Custom interfaces — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Errores y pasos de build de interfaces.

| Error | Causa | Solución |
|---|---|---|
| interfaz no aparece en `ros2 interface list` | paquete no construido/sourceado | recompilar y sourcear overlay |
| tipo externo no se genera | dependencia no declarada en rosidl | añadir `DEPENDENCIES` y `package.xml` |
| publisher y subscriber no conectan | tipos diferentes | verificar `ros2 topic type` |
| C++/Python no encuentra módulo generado | overlay antiguo | reconstruir interfaces antes de consumidores |

> **TODO — imagen futura:** esquema visual comparando `.msg`, `.srv` y `.action` con un ejemplo real de cada uno.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [5. Comunicación en ROS 2 →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)

> **Siguiente lectura recomendada:**  
> [5. Comunicación en ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
