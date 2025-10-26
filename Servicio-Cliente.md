# Índice

- [1. Qué Es](#1-Qué-Es)
- [2. Interfaces](#2-Interfaces) 
- [3. Servidor](#3-Servidor)
   - [3.1. C++](#31-C)
   - [3.2. Python](#32-Python)
- [4. Cliente](#4-Cliente)
   - [4.1. C++](#41-C)
   - [4.2. Python](#42-Python)
- [5. Instalación](#2-Instalación)
   - [5.1. Paquete C++](#51-Paquete-C)
   - [5.2. Paquete Python](#52-Paquete-Python)
- [6. Comandos](#6-Comandos)

# 1. Qué Es
# 2. Interfaces
Las interfaces son archivos [```.src```](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/srv/VarServicio.srv) los cuales dicen qué mensajes se transmiten de cliente a servidor y viceversa.

Estos archivos tienen el siguiente formato:
```
int64 a
geometry_msgs/Twist twist
---
float64 media_twist
geometry_msgs/Twist new_twist
```

Los datos que se encuentran en la parte superior (encima de ```---```) son aquellos que el cliente envía al servidor para que el servidor los utilice.

Los datos que se encuentran en la parte inferior (debajo de ```---```) son aquellos que el servidor devuelve al cliente.

Los datos que se pueden emplear en un servicio son [todos los mensajes](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje) creados.

Estos archivos ```.srv``` se encontrarán en el directorio ```/srv``` del paquete.

Los paquetes de tipo C++ pueden tener el directorio ```/srv``` tanto dentro de su paquete como en otro paquete diferente. Sin embargo, los paquetes tipo Python no pueden tener el directorio ```/src``` dentro, se necesita crear [otro paquete](https://github.com/IvanCS-Chenfu/ROS2/tree/main/interfaces_paquete_python) (tipo C++) para implementar la interfaz.

# 3. Servidor
## 3.1. C++
## 3.2. Python
# 4. Cliente
## 4.1. C++
## 4.2. Python
# 5. Instalación
## 5.1. Paquete C++
Como se comentó al principio de la página, el directorio ```/srv``` se puede econtrar tanto en el mismo paquete como en otro paquete diferente.
### 5.1.1. Nodo C++
Si el directorio ```/srv``` se encuentra dentro del paquete actual realizaremos lo siguiente.
En el archivo [package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/package.xml) añadiremos estas 3 lineas:

```xml
<build_depend>rosidl_default_generators</build_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```

En el archivo [CMakeLists.txt](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/CMakeLists.txt) añadiremos tanto la dependencia ```find_package(rosidl_default_generators REQUIRED)``` como la interfaz (con sus dependencias si en el archivo ```.srv``` hay).
```txt
rosidl_generate_interfaces(${PROJECT_NAME}
  "srv/<NOMBRE_INTERFAZ>.srv"

  DEPENDENCIES <DEPENDENCIA_1> <DEPENDENCIA_2> <DEPENDENCIA_3>
)
```

Finalmente, después de cada instalación de los nodos con ```ament_target_dependencies(...)``` se deberán añadir estas 2 lineas.
```txt
rosidl_get_typesupport_target(cpp_typesupport_target ${PROJECT_NAME} "rosidl_typesupport_cpp")
target_link_libraries(<NOMBRE_EJECUTABLE_ROS2> "${cpp_typesupport_target}")
```

Si el directorio ```/srv``` se encuentra en otro paquete, en dicho paquete habrá que realizar lo que acabamos de nombrar (excepto añadir las lineas de instalación de los nodos). Una vez realizado, en nuestro paquete (el paquete con los nodos servicio y cliente) habrá que añadir el paquete con el directorio ```/srv``` como dependencia. Esta dependencia se añadirá tanto en el archivo [package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/package.xml) (```<depend><NOMBRE_PAQUETE_CON_SRV></depend>```) como en el [CMakeLists.txt](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/CMakeLists.txt) (```find_package(<NOMBRE_PAQUETE_CON_SRV> REQUIRED)``` y en ```ament_target_dependencies```).

### 5.1.2. Nodo Python
La única diferencia con un Nodo C++ es la incompatibilidad entre ```rosidl_generate_interfaces``` y ```ament_python_install_package```. Por ello, en vez de escribir ```ament_python_install_package(${PROJECT_NAME})``` utilizaremos ```ament_python_install_package(${PROJECT_NAME}_py PACKAGE_DIR ${PROJECT_NAME})```.

## 5.2. Paquete Python
Como se comentó al principio de la página, el directorio ```/srv``` se encontrará obligatoriamente en otro [paquete diferente (paquete C++)](https://github.com/IvanCS-Chenfu/ROS2/tree/main/interfaces_paquete_python).

En este nuevo paquete añadiremos lo siguiente:
En el archivo [package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/package.xml) añadiremos estas 3 lineas:

```xml
<build_depend>rosidl_default_generators</build_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```

En el archivo [CMakeLists.txt](http://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/CMakeLists.txt) añadiremos tanto la dependencia ```find_package(rosidl_default_generators REQUIRED)``` como la interfaz (con sus dependencias si en el archivo ```.srv``` hay).
```txt
rosidl_generate_interfaces(${PROJECT_NAME}
  "srv/<NOMBRE_INTERFAZ>.srv"

  DEPENDENCIES <DEPENDENCIA_1> <DEPENDENCIA_2> <DEPENDENCIA_3>
)
```

Una vez creado el nuevo paquete, podemos incluir dicho paquete en los scripts de Python como se ve en los códigos de esta página.

# 6. Comandos