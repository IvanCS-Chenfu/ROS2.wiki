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
Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#2-Nodo-C) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/serv_accion.cpp) nuestro nodo recibirá mensajes de un cliente siguiendo [esta interfaz](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/action/VarAction.action).

Añadimos estas librerías para crear el servidor de la acción.
```cpp
#include <rclcpp_action/rclcpp_action.hpp>                      // Librería necesaria para crear la acción.
#include <memory>
#include <thread>
```

Añadiremos también la interfaz y sus dependencias.
```cpp
#include "paquete_cpp/action/var_action.hpp"        // Añadir interfaz usada en el servicio.
#include <geometry_msgs/msg/vector3.hpp>            // Añadir dependencia de la interfaz
```

Para abreviar, en este ejemplo utilizamos estos dos alias:
```cpp
using VarAction = paquete_cpp::action::VarAction;
using GoalHandleVarAction = rclcpp_action::ServerGoalHandle<VarAction>;
```

Crearemos en objeto del servicio de la acción.
```c
rclcpp_action::Server<VarAction>::SharedPtr objeto_servicio_accion;     // Creamos el objeto del servicio de la acción
```

Le asignaremos al objeto el tipo de interfaz (```rclcpp_action::create_server<VarAction>```), el nombre de la acción (```Nombre_Accion```), y las tres funciones callback que comentaremos a continuación.
```c
// Añadimos al objeto del servidor de la acción el tipo de interfaz a utilizar, el nombre de la acción el cual
// el cliente de la acción debe llamar para acceder a él, y el nombre de las función callback (explicadas después).
objeto_servicio_accion = rclcpp_action::create_server<VarAction>(this, "Nombre_Accion",
   std::bind(&Clase_Servicio_Accion::handle_goal, this, std::placeholders::_1, std::placeholders::_2),
   std::bind(&Clase_Servicio_Accion::handle_cancel, this, std::placeholders::_1),
   std::bind(&Clase_Servicio_Accion::handle_accepted, this, std::placeholders::_1));
```

Función Callback ```handle_goal```: Dice si acepta o no los datos enviados por el cliente de la acción.
```cpp
// Se llama cuando el cliente de la acción realiza la petición
rclcpp_action::GoalResponse handle_goal(const rclcpp_action::GoalUUID &, std::shared_ptr<const VarAction::Goal> goal)
    {
        (void)goal;
        RCLCPP_INFO(this->get_logger(), "Goal recibido: a=%d, b=%d", goal->a, goal->b);

        // Si devolvemos (ACCEPT_AND_EXECUTE) se llama a la función "handle_accepted" (y se interrumpe la acción anterior)
        // Si devolvemos (ACCEPT_AND_DEFER) se espera a que termine la acción anterior y se llama a "handle_accepted"
        // Si devolvemos (REJECT) rechazamos el goal y no se llama a "handle_accepted"
        return rclcpp_action::GoalResponse::ACCEPT_AND_EXECUTE;
    }
```

Función Callback ```handle_cancel```: Se llama cuando el cliente cancela la acción desde su nodo.
```cpp
// Se llama cuando el cliente cancela la acción (por ejemplo: goal_handle.cancel_goal_async()).
rclcpp_action::CancelResponse handle_cancel(const std::shared_ptr<GoalHandleVarAction> /*goal_handle*/)
    {
        RCLCPP_INFO(this->get_logger(), "Petición de cancelación recibida");

        // Si devolvemos (ACCEPT), la acción se cancela.
        // Si devolvemos (REJECT), la acción sigue.
        return rclcpp_action::CancelResponse::ACCEPT;
    }
```

Función Callback ```handle_accepted```: Cuando la función ```handle_goal``` acepta los datos del cliente de la acción, se llama a esta función. Esta función es bloqueante, se utiliza ```std::thread``` y ```.detach()``` con el fin de que la acción se ejecute en segundo plano para no bloquearla (por si el cliente cancela, se envían otras llamadas...).

```cpp
// Se llama cuando se acepta la petición en "handle_goal"
void handle_accepted(const std::shared_ptr<GoalHandleVarAction> goal_handle)
{
    // Llama a la función "execute" como hilo (en segundo plano) con el fin de no bloquear la acción ante otras posibles llamadas
    std::thread(&Clase_Servicio_Accion::execute, this, goal_handle).detach();
}


void execute(const std::shared_ptr<GoalHandleVarAction> goal_handle)
{
    auto feedback_msg = std::make_shared<VarAction::Feedback>();     // Creamos el objeto de nuestra interfaz que utilizaremos como feedback de la acción
            
    auto result = std::make_shared<VarAction::Result>();    // Creamos el objeto de nuestra interfaz que devolveremos al cliente al final del callback.
    result->valores.clear();                                // Hacemos de tipo "array" la variable "valores" de nuestra interfaz

    // Obtenemos los valores del cliente de la acción para utilizarlos en el bucle
    auto goal = goal_handle->get_goal();

    double x = static_cast<double>(goal->a);
    const double b = static_cast<double>(goal->b);

    rclcpp::Rate rate(2.0);     // Delay para verlo más claro en el tópico feedback (junto a rate.sleep())

    while (rclcpp::ok() && x <= b) 
    {
         feedback_msg->entre.x = x - 0.2;
         feedback_msg->entre.y = x - 0.1;
         feedback_msg->entre.z = x;

         goal_handle->publish_feedback(feedback_msg);    // Envía periódicamente los valores al tópico /feedback

         result->valores.push_back(x);

         x += 0.1;

         rate.sleep();
    }

    goal_handle->succeed(result);   // "result" se devuelve al cliente cuando el callback finaliza
}
```

Con lo siguiente obtenemos los datos dados por el cliente de la acción:
```cpp
// Obtenemos los valores del cliente de la acción para utilizarlos en el bucle
auto goal = goal_handle->get_goal();

double x = static_cast<double>(goal->a);
const double b = static_cast<double>(goal->b);
```

Con lo siguiente publicamos en el tópico del feedback de la acción.
```cpp
auto feedback_msg = std::make_shared<VarAction::Feedback>();     // Creamos el objeto de nuestra interfaz que utilizaremos como feedback de la acción
feedback_msg->entre.x = x - 0.2;
feedback_msg->entre.y = x - 0.1;
feedback_msg->entre.z = x;

goal_handle->publish_feedback(feedback_msg);    // Envía periódicamente los valores al tópico /feedback 
```
A este tópico se puede suscribir cualquier [nodo subscriptor](https://github.com/IvanCS-Chenfu/ROS2/wiki/Publisher-Subscriber#3-Subscriber) utilizando el tópico ```/<NOMBRE_ACCIÓN>/_action/feedback``` (en este ejemplo ```/Nombre_Accion/_action/feedback```).

Finalmente, cuando se termine la función callback, se enviará el resultado al cliente de la acción.
```cpp
auto result = std::make_shared<VarAction::Result>();    // Creamos el objeto de nuestra interfaz que devolveremos al cliente al final del callback.
result->valores.clear();                                // Hacemos de tipo "array" la variable "valores" de nuestra interfaz

goal_handle->succeed(result);   // "result" se devuelve al cliente cuando el callback finaliza
```

## 3.2. Python

Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#2-Nodo-Python) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/serv_accion.py) nuestro nodo recibirá mensajes de un cliente siguiendo [esta interfaz](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/action/VarAction.action).

Añadimos esta librería para crear el servidor de la acción.
```python
from rclpy.action import ActionServer       # Librería necesaria para crear la acción.
```

Añadiremos también la interfaz y sus dependencias.
```python
from interfaces_paquete_python.action import VarAction      # Añadir interfaz usada en el servicio.
from geometry_msgs.msg import Vector3                       # Añadir dependencia de la interfaz
```


Creamos el objeto del servicio de la acción añadiendole el tipo de interfaz (```VarAction```), el nombre de la acción (```Nombre_Accion```), y las función callback (```accion_callback```)

```python
# Creamos el objeto del servidor de la acción añadiendo el tipo de interfaz a utilizar, el nombre de la acción el cual
# el cliente de la acción debe llamar para acceder a él, y el nombre de la función callback.
# Esta función se llamará siempre que alguien llame al servicio de la acción
self.objeto_servicio_accion = ActionServer(self, VarAction, "Nombre_Accion", self.accion_callback)
```

Función Callback: Se llama cuando el cliente de la acción envía datos al servidor de la acción.
```python
def accion_callback(self, goal):
        
  feedback_msg = VarAction.Feedback()     # Creamos el objeto de nuestra interfaz que utilizaremos como feedback de la acción
  feedback_msg.entre = Vector3()          # Hacemos de tipo "Vector3" la variable "entre" de nuestra interfaz.
        
  result = VarAction.Result()             # Creamos el objeto de nuestra interfaz que devolveremos al cliente al final del callback.
  result.valores = []                     # Hacemos de tipo "array" la variable "valores" de nuestra interfaz
        
  x = float(goal.request.a)
  b = goal.request.b
        
  # En nuestro feedback devolveremos una variable "Vector3" con los 3 ultimos valores actuales del bucle.
  while x <= b:
            
     feedback_msg.entre.x = x-0.2
     feedback_msg.entre.y = x-0.1
     feedback_msg.entre.z = x
            
     goal.publish_feedback(feedback_msg)     # Envía periódicamente los valores al tópico /feedback
            
     result.valores.append(x)
            
     x += 0.1
            
     time.sleep(0.5)     # Delay para verlo más claro en el tópico feedback
            
  goal.succeed()       # Se ha cumplido el objetivo
        
  return result       # Devuelve result al cliente de la acción
```

Con lo siguiente obtenemos los datos dados por el cliente de la acción:
```python
x = float(goal.request.a)
b = goal.request.b 
```

Con lo siguiente publicamos en el tópico del feedback de la acción.
```python
feedback_msg = VarAction.Feedback()     # Creamos el objeto de nuestra interfaz que utilizaremos como feedback de la acción
feedback_msg.entre = Vector3()          # Hacemos de tipo "Vector3" la variable "entre" de nuestra interfaz.

feedback_msg.entre.x = x-0.2
feedback_msg.entre.y = x-0.1
feedback_msg.entre.z = x

goal.publish_feedback(feedback_msg)     # Envía periódicamente los valores al tópico /feedback
```

A este tópico se puede suscribir cualquier [nodo subscriptor](https://github.com/IvanCS-Chenfu/ROS2/wiki/Publisher-Subscriber#3-Subscriber) utilizando el tópico ```/<NOMBRE_ACCIÓN>/_action/feedback``` (en este ejemplo ```/Nombre_Accion/_action/feedback```).

Finalmente, cuando se termine la función callback, se enviará el resultado al cliente de la acción.
```python
result = VarAction.Result()             # Creamos el objeto de nuestra interfaz que devolveremos al cliente al final del callback.
result.valores = []                     # Hacemos de tipo "array" la variable "valores" de nuestra interfaz

goal.succeed()       # Se ha cumplido el objetivo
return result       # Devuelve result al cliente de la acción
```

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