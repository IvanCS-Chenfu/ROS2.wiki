# Índice

- [1. Qué Es](#1-Qué-Es)

- [2. Interfaces](#2-Interfaces)

- [3. Servidor](#3-Servidor)
   - [3.1. C++](#31-C)
   - [3.2. Python](#32-Python)

- [4. Cliente](#4-Cliente)
   - [4.1. C++](#41-C)
   - [4.2. Python](#42-Python)

- [5. Instalación](#5-Instalación)

- [6. Comandos](#6-Comandos)

# 1. Qué Es
Es recomendable ver la hoja de [servicios](https://github.com/IvanCS-Chenfu/ROS2/wiki/Servicio-Cliente) antes de empezar a aprender sobre acciones (ya que son prácticamente lo mismo y muchas de las cosas se obviarán).

# 2. Interfaces
Son prácticamente igual que en los servicios. Las diferencias son las siguientes:
- Los archivos serán de extensión [```.action```](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/action/VarAction.action) en vez de ```.srv``` y se encontrarán en un directorio llamado [```/action```](https://github.com/IvanCS-Chenfu/ROS2/tree/main/interfaces_paquete_python/action) en vez de ```/srv```.

- Los archivos ```.action``` tendrán el siguiente formato:
```txt
int32 a
int32 b
---
float64[] valores
---
geometry_msgs/Vector3 entre
```

Los datos que se encuentran en la parte superior (encima de ```---```) son aquellos que el cliente envía al servidor para que el servidor los utilice.

Los datos que se encuentran en el centro (entre ambos ```---```) son aquellos que el servidor devuelve al cliente.

Los datos que se encuentran en la parte inferior (debajo de ```---```) son aquellos que el servidor devuelve mientras está publicando (en el tópico ```/feedback```.

# 3. Servidor
## 3.1. C++
## 3.2. Python
# 4. Cliente
## 4.1. C++
## 4.2. Python
# 5. Instalación
Es exactamente igual que para [servicios](https://github.com/IvanCS-Chenfu/ROS2/wiki/Servicio-Cliente#5-Instalación).

```xml
<build_depend>rosidl_default_generators</build_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```

```txt
rosidl_generate_interfaces(${PROJECT_NAME}
  "action/<NOMBRE_INTERFAZ>.action"

  DEPENDENCIES <DEPENDENCIA_1> <DEPENDENCIA_2> <DEPENDENCIA_3>
)
```

```txt
rosidl_get_typesupport_target(cpp_typesupport_target ${PROJECT_NAME} "rosidl_typesupport_cpp")
target_link_libraries(<NOMBRE_EJECUTABLE_ROS2> "${cpp_typesupport_target}")
```

```txt
ament_python_install_package(${PROJECT_NAME}_py PACKAGE_DIR ${PROJECT_NAME})
```

# 6. Comandos