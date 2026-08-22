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

1. [¿Qué es una interfaz?](#1-que-es-una-interfaz)
2. [Mensajes `.msg`](#2-mensajes-msg)
3. [Tipos y campos](#3-tipos-y-campos)
4. [Interfaces estándar](#4-interfaces-estandar)
   - [4.1. `geometry_msgs/msg/Twist`](#4-1-twist)
5. [Interfaces personalizadas](#5-interfaces-personalizadas)
6. [Servicios `.srv`](#6-servicios-srv)
7. [Acciones `.action`](#7-acciones-action)
8. [Generación de interfaces](#8-generacion-de-interfaces)
9. [Inspección desde terminal](#9-inspeccion-desde-terminal)
10. [Errores habituales](#10-errores-habituales)
11. [Interfaces del código `legacy` y reorganización futura](#interfaces-legacy)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    H["Interfaces y Tipos de Datos"]
    H --> A1["1. ¿Qué es una interfaz?"]
    click A1 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#1-que-es-una-interfaz" "Ir a 1"
    H --> A2["2. Mensajes `.msg`"]
    click A2 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#2-mensajes-msg" "Ir a 2"
    H --> A3["3. Tipos y campos"]
    click A3 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#3-tipos-y-campos" "Ir a 3"
    H --> A4["4. Interfaces estándar"]
    click A4 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#4-interfaces-estandar" "Ir a 4"
    H --> A5["5. Interfaces personalizadas"]
    click A5 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#5-interfaces-personalizadas" "Ir a 5"
    H --> A6["6. Servicios `.srv`"]
    click A6 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#6-servicios-srv" "Ir a 6"
    H --> A7["7. Acciones `.action`"]
    click A7 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#7-acciones-action" "Ir a 7"
    H --> A8["8. Generación de interfaces"]
    click A8 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#8-generacion-de-interfaces" "Ir a 8"
    H --> A9["9. Inspección desde terminal"]
    click A9 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#9-inspeccion-desde-terminal" "Ir a 9"
    H --> A10["10. Errores habituales"]
    click A10 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#10-errores-habituales" "Ir a 10"
    H --> A11["11. Interfaces del código `legacy` y reorganización futura"]
    click A11 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos#interfaces-legacy" "Ir a 11"
```
---


<a id="1-que-es-una-interfaz"></a>

# 1. ¿Qué es una interfaz?

## 📚 Bibliografía y enlaces de interés

- [About ROS 2 interfaces](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Conceptos de mensajes, servicios y acciones.
- [Custom interfaces tutorial](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Creación de interfaces personalizadas.


- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    S1["1. ¿Qué es una interfaz?"]
    S1 --> S1_1["Concepto"]
    S1 --> S1_2["Configuración"]
    S1 --> S1_3["Ejecución"]
    S1 --> S1_4["Verificación"]
```
Una interfaz es un contrato de datos. Si un publisher publica `geometry_msgs/msg/Twist`, sus subscribers deben conocer esa misma estructura.

```mermaid
flowchart LR
    MSG[".msg"] --> TOP["Topic"]
    SRV[".srv"] --> S["Service"]
    ACT[".action"] --> A["Action"]
    TOP --> M["flujo de mensajes"]
    S --> RR["request / response"]
    A --> GFR["goal / feedback / result"]
```

La interfaz **no es el nodo** y **no contiene la lógica del robot**; solo define qué datos pueden viajar.

---


## 📝 Mini resumen del apartado 1

En este apartado se ha desarrollado **¿Qué es una interfaz?**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="2-mensajes-msg"></a>

# 2. Mensajes `.msg`

## 📚 Bibliografía y enlaces de interés

- [Understanding topics](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) — Relación entre topic y tipo de mensaje.
- [Common interfaces repository](https://github.com/ros2/common_interfaces) — Definiciones estándar de mensajes comunes.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    S2["2. Mensajes `.msg`"]
    S2 --> S2_1["Tipo"]
    S2 --> S2_2["Campos"]
    S2 --> S2_3["Serialización"]
    S2 --> S2_4["Uso"]
```
Un `.msg` contiene una lista de campos. Ejemplo conceptual:

```text
float64 temperatura
bool valido
string sensor_id
```

ROS 2 genera automáticamente código para utilizar esa estructura desde los lenguajes soportados.

---


## 📝 Mini resumen del apartado 2

En este apartado se ha desarrollado **Mensajes `.msg`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="3-tipos-y-campos"></a>

# 3. Tipos y campos

## 📚 Bibliografía y enlaces de interés

- [Interface definition format](https://design.ros2.org/articles/idl_interface_definition.html) — Modelo de definición de interfaces ROS 2/IDL.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    S3["3. Tipos y campos"]
    S3 --> S3_1["Concepto"]
    S3 --> S3_2["Configuración"]
    S3 --> S3_3["Ejecución"]
    S3 --> S3_4["Verificación"]
```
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


## 📝 Mini resumen del apartado 3

En este apartado se ha desarrollado **Tipos y campos**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="4-interfaces-estandar"></a>

# 4. Interfaces estándar

## 📚 Bibliografía y enlaces de interés

- [common_interfaces](https://github.com/ros2/common_interfaces) — Colección oficial de interfaces reutilizables.
- [geometry_msgs](https://docs.ros.org/en/iron/p/geometry_msgs/) — Mensajes geométricos de ROS 2 Iron.
- [sensor_msgs](https://docs.ros.org/en/iron/p/sensor_msgs/) — Mensajes habituales de sensores.
- [nav_msgs](https://docs.ros.org/en/iron/p/nav_msgs/) — Mensajes habituales de navegación.


## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    S4["4. Interfaces estándar"]
    S4 --> S4_1["4.1. `geometry_msgs/msg/Twist`"]
```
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

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB4_1_1["4.1. `geometry_msgs/msg/Twist`"]
    SUB4_1_1 --> SUB4_1_1_1["linear"]
    SUB4_1_1 --> SUB4_1_1_2["angular"]
    SUB4_1_1 --> SUB4_1_1_3["unidades"]
    SUB4_1_1 --> SUB4_1_1_4["semántica"]
```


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


## 📝 Mini resumen del apartado 4

En este apartado se ha desarrollado **Interfaces estándar**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **4.1. `geometry_msgs/msg/Twist`:** debe poder relacionarse con el objetivo general de **Interfaces estándar** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="5-interfaces-personalizadas"></a>

# 5. Interfaces personalizadas

## 📚 Bibliografía y enlaces de interés

- [Custom interfaces — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Creación y uso de mensajes/servicios propios.
- [rosidl](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Sistema de generación de interfaces.


- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    S5["5. Interfaces personalizadas"]
    S5 --> S5_1["msg"]
    S5 --> S5_2["srv"]
    S5 --> S5_3["action"]
    S5 --> S5_4["rosidl"]
```
Se crean cuando los datos del proyecto no encajan en interfaces estándar o cuando se necesita un contrato específico de aplicación.

El repositorio contiene:

- [`legacy/interfaces_paquete_python/srv/VarServicio.srv`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/interfaces_paquete_python/srv/VarServicio.srv)
- [`legacy/interfaces_paquete_python/action/VarAction.action`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/interfaces_paquete_python/action/VarAction.action)

> [!TIP]
> Si una interfaz es compartida por varios paquetes y lenguajes, un paquete dedicado de interfaces evita acoplarla innecesariamente a un nodo concreto.

---


## 📝 Mini resumen del apartado 5

En este apartado se ha desarrollado **Interfaces personalizadas**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **archivo:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **rosidl:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **dependencias:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **uso:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="6-servicios-srv"></a>

# 6. Servicios `.srv`

## 📚 Bibliografía y enlaces de interés

- [Understanding services](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html) — Modelo request/response.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    S6["6. Servicios `.srv`"]
    S6 --> S6_1["Concepto"]
    S6 --> S6_2["Configuración"]
    S6 --> S6_3["Ejecución"]
    S6 --> S6_4["Verificación"]
```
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
    C["Client"] -->|a + Twist| S["Service"]
    S -->|media_twist + new_twist| C
```

El funcionamiento de servidor y cliente se estudia en [Comunicación → Servicios y clientes](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-servicios-y-clientes).

---


## 📝 Mini resumen del apartado 6

En este apartado se ha desarrollado **Servicios `.srv`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Request:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **separador:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Response:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **generación:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="7-acciones-action"></a>

# 7. Acciones `.action`

## 📚 Bibliografía y enlaces de interés

- [Understanding actions](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) — Modelo Goal/Result/Feedback.
- [Actions concept](https://docs.ros.org/en/iron/Concepts/Basic/About-Actions.html) — Arquitectura de acciones ROS 2.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    S7["7. Acciones `.action`"]
    S7 --> S7_1["Concepto"]
    S7 --> S7_2["Configuración"]
    S7 --> S7_3["Ejecución"]
    S7 --> S7_4["Verificación"]
```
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
    C["Action Client"] -->|Goal a,b| S["Action Server"]
    S -->|Feedback entre| C
    S -->|Result valores| C
```

El control de goal, feedback, resultado y cancelación se estudia en [Comunicación → Acciones](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#5-actions).

---


## 📝 Mini resumen del apartado 7

En este apartado se ha desarrollado **Acciones `.action`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Goal:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Result:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Feedback:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **generación:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="8-generacion-de-interfaces"></a>

# 8. Generación de interfaces

## 📚 Bibliografía y enlaces de interés

- [Custom interfaces tutorial](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Configuración de `rosidl_default_generators`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    S8["8. Generación de interfaces"]
    S8 --> S8_1["msg"]
    S8 --> S8_2["srv"]
    S8 --> S8_3["action"]
    S8 --> S8_4["rosidl"]
```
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


## 📝 Mini resumen del apartado 8

En este apartado se ha desarrollado **Generación de interfaces**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="9-inspeccion-desde-terminal"></a>

# 9. Inspección desde terminal

## 📚 Bibliografía y enlaces de interés

- [ROS 2 CLI tools](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Herramientas de introspección de interfaces.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    S9["9. Inspección desde terminal"]
    S9 --> S9_1["Concepto"]
    S9 --> S9_2["Configuración"]
    S9 --> S9_3["Ejecución"]
    S9 --> S9_4["Verificación"]
```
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


## 📝 Mini resumen del apartado 9

En este apartado se ha desarrollado **Inspección desde terminal**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="10-errores-habituales"></a>

# 10. Errores habituales

## 📚 Bibliografía y enlaces de interés

- [Custom interfaces — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Errores y pasos de build de interfaces.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    S10["10. Errores habituales"]
    S10 --> S10_1["Síntoma"]
    S10 --> S10_2["Causa"]
    S10 --> S10_3["Diagnóstico"]
    S10 --> S10_4["Solución"]
```
| Error | Causa | Solución |
|---|---|---|
| interfaz no aparece en `ros2 interface list` | paquete no construido/sourceado | recompilar y sourcear overlay |
| tipo externo no se genera | dependencia no declarada en rosidl | añadir `DEPENDENCIES` y `package.xml` |
| publisher y subscriber no conectan | tipos diferentes | verificar `ros2 topic type` |
| C++/Python no encuentra módulo generado | overlay antiguo | reconstruir interfaces antes de consumidores |

> **TODO — imagen futura:** esquema visual comparando `.msg`, `.srv` y `.action` con un ejemplo real de cada uno.

---

<a id="continuacion"></a>

---

## 📝 Mini resumen del apartado 10

En este apartado se ha desarrollado **Errores habituales**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="interfaces-legacy"></a>


# 11. Interfaces del código `legacy` y reorganización futura

## 📚 Bibliografía y enlaces de interés

- [Custom ROS 2 interfaces](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html)
- [About interfaces](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html)
- [rosidl interface definition](https://design.ros2.org/articles/legacy_interface_definition.html)

## 🧠 Mapa del apartado 11

```mermaid
flowchart LR
    DEF["Definición"] --> GEN["rosidl genera código"] --> CPP["C++"]
    GEN --> PY["Python"]
    CPP --> WIRE["Mismo contrato"]
    PY --> WIRE
```

El código antiguo duplica `VarServicio.srv` y `VarAction.action` en más de un paquete. La versión futura debería elegir **una fuente canónica** de interfaces compartidas.

### Servicio histórico

```srv
int64 a
geometry_msgs/Twist twist
---
float64 media_twist
geometry_msgs/Twist new_twist
```

### Action histórica

```action
int32 a
int32 b
---
float64[] valores
---
geometry_msgs/Vector3 entre
```

Al diseñar interfaces nuevas conviene revisar:

- semántica de cada campo y unidades;
- nombres estables y descriptivos;
- si existe ya una interfaz estándar equivalente;
- dependencia entre paquetes;
- compatibilidad entre C++ y Python;
- si el contrato obliga innecesariamente a una implementación concreta.

### ⚠️ Error real detectado en el repositorio antiguo

Algunos nodos Python importan `interfaces_paquete_python`, pero el `package.xml` del paquete consumidor no declara siempre esa dependencia. Al reorganizar el repositorio en el futuro, todas las dependencias de build/exec necesarias deben declararse explícitamente.

## 📝 Mini resumen del apartado 11

Una interfaz no “pertenece” al cliente ni al servidor y tampoco a C++ o Python. Es un contrato compartido que debe tener una ubicación canónica y dependencias bien declaradas.

## ➡️ Siguiente lectura recomendada

### [5. Comunicación en ROS 2 →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)

> [5. Comunicación en ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
