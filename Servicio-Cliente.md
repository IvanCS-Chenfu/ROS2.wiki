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
Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#2-Nodo-C) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/servicio.cpp) nuestro nodo recibirá mensajes de un cliente siguiendo [esta interfaz](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/srv/VarServicio.srv).

Como hemos mencionado antes, el directorio ```/srv``` se puede encontrar tanto dentro del mismo paquete como en otro. 

Si es el mismo introduciremos estas librerías:
```cpp
#include "paquete_cpp/srv/var_servicio.hpp"         // Añadir interfaz usada en el servicio.
#include <geometry_msgs/msg/twist.hpp>              // Añadir dependencia de la interfaz.
```

Si no es el mismo, estas (a demás de cambiar cada ```<paquete_cpp::srv::VarServicio>``` por ```<interfaces_paquete_python::srv::VarServicio>```):
```cpp
#include "interfaces_paquete_python/srv/var_servicio.hpp"         // Añadir interfaz usada en el servicio.
#include <geometry_msgs/msg/twist.hpp>                            // Añadir dependencia de la interfaz.
```

A continuación, crearemos el objeto del servicio
```c
rclcpp::Service<paquete_cpp::srv::VarServicio>::SharedPtr objeto_servicio;
```
y le añadiremos la interfaz (```<paquete_cpp::srv::VarServicio>```), el nombre del servicio (```Nombre_Servicio```) y la función callback (```servicio_callback```) la cual se llamará siempre que el cliente active el servicio.
```cpp
// Le damos al objeto del servidor el tipo de interfaz a utilizar, el nombre del servicio el cual
            // el cliente debe llamar para acceder a él, y el nombre de la función callback.
            // Esta función se llamará siempre que alguien llame al servicio
           objeto_servicio = this->create_service<paquete_cpp::srv::VarServicio>
           ("Nombre_Servicio", std::bind(&Clase_Servicio::servicio_callback, this, std::placeholders::_1, std::placeholders::_2, std::placeholders::_3));
```

Después crearemos la función callback. En este ejemplo la función obtiene datos twist y hace la media y lo multiplica por una variable.
```cpp
void servicio_callback(
        const std::shared_ptr<rmw_request_id_t>,
        const std::shared_ptr<paquete_cpp::srv::VarServicio::Request> request,
        std::shared_ptr<paquete_cpp::srv::VarServicio::Response> response)
    {   
        // Recibe los datos "twist" dados por el cliente y hace la media).
        response->media_twist = (request->twist.linear.x + request->twist.linear.y + request->twist.linear.z 
                                 + request->twist.angular.x + request->twist.angular.y + request->twist.angular.z) / 6.0;

        RCLCPP_INFO(this->get_logger(), "Se ha recibido: (l_x = %f, l_y = %f, l_z = %f, a_x = %f, a_y = %f, a_z = %f)\nLa media: (media = %f)",
                                        request->twist.linear.x, request->twist.linear.y, request->twist.linear.z,
                                        request->twist.angular.x, request->twist.angular.y, request->twist.angular.z,
                                        response->media_twist);
        
        // Recibe los datos dados por el cliente y multiplica a * twist).
        response->new_twist.linear.x  = request->a * request->twist.linear.x;
        response->new_twist.linear.y  = request->a * request->twist.linear.y;
        response->new_twist.linear.z  = request->a * request->twist.linear.z;
        response->new_twist.angular.x = request->a * request->twist.angular.x;
        response->new_twist.angular.y = request->a * request->twist.angular.y;
        response->new_twist.angular.z = request->a * request->twist.angular.z;
        
        RCLCPP_INFO(this->get_logger(), "Se ha recibido: (a = %ld)", request->a);   // Devuelve al cliente la respuesta.
    }
```

Los datos que empiezan por ```request->``` son aquellos recibidos por el cliente. Los que empiezan por ```reponse->``` son los que al terminar la función callback se devolverán al cliente.

## 3.2. Python

Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#3-Nodo-Python) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/servicio.py) nuestro nodo recibirá mensajes de un cliente siguiendo [esta interfaz](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/srv/VarServicio.srv).

Como hemos mencionado antes, el directorio ```/srv``` se puede encontrar tanto dentro del mismo paquete como en otro. 

Si es el mismo introduciremos estas librerías:
```python
from paquete_cpp.srv import VarServicio       # Añadir interfaz usada en el servicio.
from geometry_msgs.msg import Twist           # Añadir dependencia de la interfaz
```

Si no es el mismo, estas:
```python
from interfaces_paquete_python.srv import VarServicio       # Añadir interfaz usada en el servicio.
from geometry_msgs.msg import Twist                         # Añadir dependencia de la interfaz
```

A continuación, crearemos el objeto del servicio y le añadiremos la interfaz ```VarServicio```, el nombre del servicio ```Nombre_Servicio``` y la función callback ```servicio_callback``` la cual se llamará siempre que el cliente active el servicio.
```python
# Creamos el objeto del servidor añadiendo el tipo de interfaz a utilizar, el nombre del servicio el cual
# el cliente debe llamar para acceder a él, y el nombre de la función callback.
# Esta función se llamará siempre que alguien llame al servicio
self.objeto_servicio = self.create_service(VarServicio, 'Nombre_Servicio', self.servicio_callback)
```

Después crearemos la función callback. En este ejemplo la función obtiene datos twist y hace la media y lo multiplica por una variable.
```python
def servicio_callback(self, request, response):
        
    # Recibe los datos "twist" dados por el cliente y hace la media).
    response.media_twist = (request.twist.linear.x + request.twist.linear.y + request.twist.linear.z 
                            + request.twist.angular.x + request.twist.angular.y + request.twist.angular.z)/6.0
   
    self.get_logger().info("Se ha recibido: (l_x = %f, l_y = %f, l_z = %f, a_x = %f, a_y = %f, a_z = %f)\nLa media: (media = %f)" %
                           (request.twist.linear.x, request.twist.linear.y, request.twist.linear.z,
                            request.twist.angular.x, request.twist.angular.y, request.twist.angular.z,
                            response.media_twist))
        
    # Recibe los datos dados por el cliente y multiplica a * twist).
    response.new_twist = Twist()
    response.new_twist.linear.x = request.a * request.twist.linear.x
    response.new_twist.linear.y = request.a * request.twist.linear.y
    response.new_twist.linear.z = request.a * request.twist.linear.z
    
    response.new_twist.angular.x = request.a * request.twist.angular.x
    response.new_twist.angular.y = request.a * request.twist.angular.y
    response.new_twist.angular.z = request.a * request.twist.angular.z
    
    self.get_logger().info("Se ha recibido: (a = %d)" % (request.a))
        
    return response     # Devuelve al cliente la respuesta.
```

Los datos que empiezan por ```request.``` son aquellos recibidos por el cliente. Los que empiezan por ```reponse.``` son los que al terminar la función callback se devolverán al cliente.

# 4. Cliente
## 4.1. C++
Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#2-Nodo-C) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/cliente.cpp) nuestro nodo enviará mensajes a un servidor siguiendo [esta interfaz](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/srv/VarServicio.srv).

Como hemos mencionado antes, el directorio ```/srv``` se puede encontrar tanto dentro del mismo paquete como en otro. 

Si es el mismo introduciremos estas librerías:
```cpp
#include "paquete_cpp/srv/var_servicio.hpp"         // Añadir interfaz usada en el servicio.
#include <geometry_msgs/msg/twist.hpp>              // Añadir dependencia de la interfaz.
```

Si no es el mismo, estas (a demás de cambiar cada ```<paquete_cpp::srv::VarServicio>``` por ```<interfaces_paquete_python::srv::VarServicio>```):
```cpp
#include "interfaces_paquete_python/srv/var_servicio.hpp"         // Añadir interfaz usada en el servicio.
#include <geometry_msgs/msg/twist.hpp>                            // Añadir dependencia de la interfaz.
```

A continuación, crearemos el objeto del cliente y el objeto de la variable a enviar.
```c
rclcpp::Client<paquete_cpp::srv::VarServicio>::SharedPtr objeto_cliente;
std::shared_ptr<paquete_cpp::srv::VarServicio::Request> request;
```
Al objeto del cliente le añadimos el nombre del servicio (```Nombre_Servicio```) y a ambos le añadimos la interfaz (```<paquete_cpp::srv::VarServicio>```).
```cpp
// Creamos el objeto del cliente añadiendo el tipo de interfaz a utilizar, el nombre del servicio al que llamar.
objeto_cliente = this->create_client<paquete_cpp::srv::VarServicio>("Nombre_Servicio");

// Bucle del que no sale hasta que el cliente encuentre al servidor querido. Se repite cada 1 segundo.
while (!objeto_cliente->wait_for_service(1s)) 
{
    RCLCPP_INFO(this->get_logger(), "Servicio no disponible");
}

request = std::make_shared<paquete_cpp::srv::VarServicio::Request>();   // Creamos el objeto de la datos a enviar.
```

Le damos valores a las variables que queremos enviar
```cpp
// Declaramos los valores a enviar al servicio
request->a = a;
request->twist.linear.x = twist_1;
request->twist.linear.y = twist_1;
request->twist.linear.z = twist_1;

request->twist.angular.x = twist_2;
request->twist.angular.y = twist_2;
request->twist.angular.z = twist_2;
```

Finalmente enviamos los valores y nos quedamos esperando al servidor a que nos devuelva los nuevos datos.
```cpp
auto future_result = objeto_cliente->async_send_request(request);   // Enviamos los valores al servicio y obtenemos una respuesta.

rclcpp::spin_until_future_complete(this->get_node_base_interface(), future_result);     // Nos quedamos en bucle esperando hasta recibir la respuesta.
```

Finalmente si realizamos la siguiente igualación ```auto response = future_result.get();```, el cliente podrá obtener los datos del servidor de la siguiente manera:
```cpp
RCLCPP_INFO(objeto_nodo->get_logger(), "Resultado del Servicio: (Media = %f) y (Nuevo Twist = [%f, %f, %f], [%f, %f, %f])",
      response->media_twist,
      response->new_twist.linear.x, response->new_twist.linear.y, response->new_twist.linear.z,
      response->new_twist.angular.x, response->new_twist.angular.y, response->new_twist.angular.z);
```
## 4.2. Python

Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#2-Nodo-Python) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/cliente.py) nuestro nodo enviará mensajes a un servidor siguiendo [esta interfaz](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/srv/VarServicio.srv).

Como hemos mencionado antes, el directorio ```/srv``` se puede encontrar tanto dentro del mismo paquete como en otro. 

Si es el mismo introduciremos estas librerías:
```cpp
from paquete_cpp.srv import VarServicio       # Añadir interfaz usada en el servicio.
from geometry_msgs.msg import Twist           # Añadir dependencia de la interfaz
```

Si no es el mismo, estas:
```cpp
from interfaces_paquete_python.srv import VarServicio       # Añadir interfaz usada en el servicio.
from geometry_msgs.msg import Twist                         # Añadir dependencia de la interfaz
```

A continuación, crearemos el objeto del cliente y el objeto de la variable a enviar.
```python
# Creamos el objeto del cliente añadiendo el tipo de interfaz a utilizar, el nombre del servicio al que llamar.
self.objeto_cliente = self.create_client(VarServicio, 'Nombre_Servicio')  

# Bucle del que no sale hasta que el cliente encuentre al servidor querido. Se repite cada 1 segundo.
while not self.objeto_cliente.wait_for_service(timeout_sec=1.0):
    self.get_logger().info("Servicio no disponible")
            
self.request = VarServicio.Request()    # Creamos el objeto de la datos a enviar.
```

Le damos valores a las variables que queremos enviar
```python
# Declaramos los valores a enviar al servicio
self.request.a = a
        
self.request.twist = Twist()
self.request.twist.linear.x = twist_1
self.request.twist.linear.y = twist_1
self.request.twist.linear.z = twist_1
        
self.request.twist.angular.x = twist_2
self.request.twist.angular.y = twist_2
self.request.twist.angular.z = twist_2
```

Finalmente enviamos los valores y nos quedamos esperando al servidor a que nos devuelva los nuevos datos.
```cpp
self.future = self.objeto_cliente.call_async(self.request)  # Enviamos los valores al servicio y obtenemos una respuesta.

rclpy.spin_until_future_complete(self,self.future)  # Nos quedamos en bucle esperando hasta recibir la respuesta.
```

Finalmente si realizamos la siguiente igualación ```response = self.future.result()```, el cliente podrá obtener los datos del servidor de la siguiente manera:
```cpp
objeto_nodo.get_logger().info("Resultado del Servicio: (Media =  %f) y (Nuevo Twist = [%f, %f, %f], [%f, %f, %f])" % 
                            (response.media_twist, 
                             response.new_twist.linear.x, response.new_twist.linear.y, response.new_twist.linear.z,
                             response.new_twist.angular.x, response.new_twist.angular.y, response.new_twist.angular.z))
```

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
- ```ros2 service call <NOMBRE_SERVICIO> <DATOS>```: Llamar a un servicio proporcionandole unos datos para que te devuelva la respuesta.
- ```ros2 service type <NOMBRE_SERVICIO>```: Te dice el tipo de interfaz que utiliza el servicio.
- ```ros2 service find <INTERFAZ>```: Te dice los nombres de los servicios activos que utilizan dicha interfaz.
- ```ros2 service list <NOMBRE_SERVICIO>```: Te hace una lista con todos los nombres de los servicios activos.