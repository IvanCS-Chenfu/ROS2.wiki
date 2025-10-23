# Índice
- [1. Qué Es](#1-Qué-Es)

- [2. Nodo C++](#2-Nodo-C)
   - [2.1. Código](#21-Código) 
   - [2.2. Paquete C++](#22-Paquete-C)
   - [2.3. Paquete Python](#23-Paquete-Python)

- [3. Nodo Python](#3-Nodo-Python)
   - [3.1. Código](#31-Código) 
   - [3.2. Paquete C++](#32-Paquete-C)
   - [3.3. Paquete Python](#33-Paquete-Python)

- [4. Comandos](#4-Comandos)

# 1. Qué Es
# 2. Nodo C++
## 2.1. Código
## 2.2. Paquete C++
## 2.3. Paquete Python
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
    rclpy.spin(objeto_nodo)     # Hace  que al llamar al nodo en la terminal, este no se cierre a menos que se pulte ctr+c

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
## 3.3. Paquete Python
El script que observaremos es el de [nodo.py](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/nodo.py). Para instalar dicho nodo en el paquete (con el fin de poder utilizar los comandos de ROS2), editaremos al script [setup.py](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/setup.py). 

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

Una vez instalados los nodos podemos utilizar en la terminal los comandos empezados por ```ros2 node```.
- ```ros2 node info <NOMBRE_NODO>```: Muestra información del nodo (publishers, subscribers, sevicios, acciones...).
- ```ros2 node list```: muestra el nombre de todos los nodos activos.