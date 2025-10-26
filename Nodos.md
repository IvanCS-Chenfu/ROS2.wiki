# Índice
- [1. Qué Es](#1-Qué-Es)

- [2. Nodo C++](#2-Nodo-C)
   - [2.1. Código](#21-Código) 
   - [2.2. Paquete C++](#22-Paquete-C)

- [3. Nodo Python](#3-Nodo-Python)
   - [3.1. Código](#31-Código) 
   - [3.2. Paquete C++](#32-Paquete-C)
   - [3.3. Paquete Python](#33-Paquete-Python)

- [4. Comandos](#4-Comandos)

# 1. Qué Es
# 2. Nodo C++
## 2.1. Código

En primer lugar importaremos la librería de ROS2 para nodos de C++ ```rclcpp```.
```cpp
#include "rclcpp/rclcpp.hpp"
```
Como nuestro nodo ahora depende de la librería ```rclcpp```, hay que añadir la siguiente linea en el archivo [package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/package.xml) como dependencia.

```xml
<depend>rclcpp</depend>
```

Utilizaremos la función ```Node``` para crear una clase la cual nos ayude a inicializar el nodo dándole un nombre.
```cpp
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
```

Finlamente en la fución ```main``` de nuestro programa se iniciará ROS2, se creará el objeto del nodo (el cual será necesario en un futuro para realizar operaciones de ROS2) y se cerrará ROS2. Queremos que el nodo se mantenga "vivo" para que esté realizando siempre su acción, por ello utilizaremos la función ```spin```.

```cpp
int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);       // Inicia ROS2

    auto objeto_nodo = std::make_shared<Clase_Nodo>();    // Creamos el objeto del Nodo
    rclcpp::spin(objeto_nodo);    // Hace  que al llamar al nodo en la terminal, este no se cierre a menos que se pulse ctr+c

    rclcpp::shutdown();             // Cierra ROS2
    return 0;
}
```

## 2.2. Paquete C++
Los nodos escritos en C++ solo se pueden instalar en paquetes con el archivo CMakeLists.txt.
Ya añadida la dependencia ```rclcpp``` en el script package.xml, hay que introducirla en el archivo [CMakeLists.txt](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/CMakeLists.txt).

```CMake
find_package(rclcpp REQUIRED)
```

Crearemos cada ejecutable de ROS2 de la siguiente forma:

```CMake
add_executable(<NOMBRE_EJECUTABLE_ROS2> <PATH_SCRIPT>.cpp)
ament_target_dependencies(NOMBRE_EJECUTABLE_ROS2 <DEPENDENCIA1> <DEPENDENCIA2> <DEPENDENCIA3>)

install(TARGETS
  <NOMBRE_EJECUTABLE_ROS2_1> 
  <NOMBRE_EJECUTABLE_ROS2_2> 
  <NOMBRE_EJECUTABLE_ROS2_3> 
  DESTINATION lib/${PROJECT_NAME})
```

Los ```<PATH_SCRIPT>.cpp``` empiezan dentro del paquete, por ejemplo, ```src/nodo.cpp```.

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/nodo.cpp), el ejecutable ```cpp_node``` solo tiene la dependencia ```rclcpp```.

# 3. Nodo Python
## 3.1. Código
En cada nodo de Python deveremos poner el siguiente comentario al principio indicando el entorno ```python3```. 
```python
#!/usr/bin/env python3
```

A continuación, importaremos la librería de ROS2 para nodos de Python ```rclpy```. De dicha librería necesitaremos importar la función ```Node```.

```python
import rclpy
from rclpy.node import Node
```

Como nuestro nodo ahora depende de la librería ```rclpy```, hay que añadir la siguiente linea en el archivo [package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/package.xml) como dependencia.

```xml
<depend>rclpy</depend>
```

Utilizaremos la función ```Node``` para crear una clase la cual nos ayude a inicializar el nodo dándole un nombre.

```python
class Clase_Nodo(Node):             # Clase que creamos heredando una clase de rclpy

    def __init__(self):
        super().__init__("nombre_nodo")     # Aquí insertamos el nombre del nodo
        
        self.get_logger().info("Baboleiro")
```

Finlamente en la fución ```main``` de nuestro programa se iniciará ROS2, se creará el objeto del nodo (el cual será necesario en un futuro para realizar operaciones de ROS2) y se cerrará ROS2. Queremos que el nodo se mantenga "vivo" para que esté realizando siempre su acción, por ello utilizaremos la función ```spin```.

```python
def main(args=None):
    rclpy.init(args=args)       # Inicia ROS2
    
    objeto_nodo = Clase_Nodo()  # Creamos el objeto del Nodo
    rclpy.spin(objeto_nodo)     # Hace  que al llamar al nodo en la terminal, este no se cierre a menos que se pulse ctr+c

    rclpy.shutdown()            # Cierra ROS2

if __name__ == '__main__':
    main()
```

Una vez programado el nodo, tienes que volver ejecutable el archivo .python.
Si observamos el archivo con el comando ```ls```, lo vemos en blanco. Eso significa que no es un ejecutable.

<p align="center">
   <img width="100" alt="image" src="https://github.com/user-attachments/assets/8de79837-9dc5-43ea-afa8-735efc2af24e" />
</p>

Si utilizamos el comando ```chmod +x <NOMBRE_SCRIPT>.py``` (siendo en el ejemplo ```<NOMBRE_SCRIPT>.py``` = ```nodo.py```) veremos que con el comando ```ls```, el archivo ha cambiado a color verde.

<p align="center">
   <img width="100" alt="image" src="https://github.com/user-attachments/assets/293eace9-0f44-4341-beae-944375532fc3" />
</p>

## 3.2. Paquete C++
El script que observaremos es el de [nodo.py](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/paquete_cpp/nodo.py). Para instalar dicho nodo en el paquete (con el fin de poder utilizar los comandos de ROS2), editaremos los scripts [package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/package.xml) y [CMakeLists.txt](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/CMakeLists.txt).

Esto se puede realizar de dos formas:

- Sencillo.

En el archivo CMakeLists.txt añade lo siguiente:

```CMake
install(PROGRAMS
  <PATH_SCRIPT1>.py
  <PATH_SCRIPT2>.py
  <PATH_SCRIPT3>.py
  DESTINATION lib/${PROJECT_NAME}
)
```

Los ```<PATH_SCRIPT>.py``` empiezan dentro del paquete, por ejemplo, ```src/nodo.py```

- Complejo pero más fiable.

Creamos un directorio dentro del paquete con el mismo nombre del paquete. En ese directorio introduciremos todos los scripts de Python y añadiremos uno más llamado ```__init__.py``` el cual se encontrará vacío.

En el archivo package.xml añadiremos la siguiente linea:
```xml
<buildtool_depend>ament_cmake_python</buildtool_depend>
```

En el archivo CMakeLists.txt añadiremos lo siguiente:
Con el fin de añadir la dependencia anterior y la dependencia ```rclpy```.

```CMake
find_package(rclpy REQUIRED)
find_package(ament_cmake_python REQUIRED)
```

Antes de instalar los ejecutables escribimos la siguiente linea:
```CMake
ament_python_install_package(${PROJECT_NAME})
```

Al igual que en el otro método, instalaremos los scripts de Python.
```CMake
install(PROGRAMS
  <NOMBRE_PAQUETE>/<NOMBRE_SCRIPT1>.py
  <NOMBRE_PAQUETE>/<NOMBRE_SCRIPT2>.py
  <NOMBRE_PAQUETE>/<NOMBRE_SCRIPT3>.py
  DESTINATION lib/${PROJECT_NAME}
)
```

## 3.3. Paquete Python
Estos paquetes solo permiten nodos en Python.

El script que observaremos es el de [nodo.py](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/nodo.py). Para instalar dicho nodo en el paquete (con el fin de poder utilizar los comandos de ROS2), editaremos el script [setup.py](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/setup.py). 

En el apartado ```'console_scripts'``` dentro de ```entry_points``` dentro de ```setup```, añadiremos nuestro script. El formato será ```<NOMBRE_EJECUTABLE_ROS2> = <NOMBRE_PAQUETE>.<NOMBRE_SCRIPT>.main```, siendo ```main``` la función a llamar dentro del script. 

```python
entry_points={
        'console_scripts': [
            "python_node = paquete_python.nodo:main"
        ],
    },
)
```

Recuerda realizar el ```colcon build``` y el ```source install/setup.bash```

# 4. Comandos
Para llamar a un ejecutable de ROS2, escribiremos el siguiente comando en la terminal.

```bash
ros2 run <NOMBRE_PAQUETE> <NOMBRE_EJECUTABLE_ROS2>
```

Una vez ejecutado el nodo, si cerramos la terminal (o pulsamos ctr+c) cerraremos el nodo. Para ejecutar varios nodos a la vez es necesario abrir varias terminales. Es recomendado instalar ["Terminator"](https://atareao.es/software/utilidades/terminator-un-meta-terminal-ubuntu/)

Una vez instalados los nodos podemos utilizar en la terminal los comandos empezados por ```ros2 node```.
- ```ros2 node info <NOMBRE_NODO>```: Muestra información del nodo (publishers, subscribers, sevicios, acciones...).
- ```ros2 node list```: muestra el nombre de todos los nodos activos.