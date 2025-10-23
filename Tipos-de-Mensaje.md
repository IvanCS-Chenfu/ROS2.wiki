# Índice
- [1. Para Qué Sirven Los Mensajes](#1-Para-Qué-Sirven-Los-Mensajes)

- [2. Observar El Mensaje Usado](#2-Observar-El-Mensaje-Usado)

- [3. Tipos](#3-Tipos)
   - [3.1. Geometry Msgs](#31-Geometry-Msgs)


# 1. Para Qué Sirven Los Mensajes

# 2. Observar El Mensaje Usado

Una vez elegido el mensaje que vamos a utilizar, querremos ver los tipos de datos que conforman dicho mensaje. Para ello utilizamos el siguiente comando:
```bash
ros2 interface show <TIPO_DE_MENSAJE>
```
Por ejemplo, si ```<TIPO_DE_MENSAJE>``` = ```geometry_msgs/msg/Twist``` podremos ver algo como lo de la siguiente imagen.

<p align="center">
   <img width="600"  alt="image" src="https://github.com/user-attachments/assets/e2fdc8dc-441e-4727-a345-1128679f53fa" />
</p>



# 3. Tipos
Con el fin de saber todos los mensajes que tenemos instalados los cuales podemos utilizar, utiliza el comando siguiente:

```bash
ros2 interface list --only-msgs
```

## 3.1. Geometry Msgs

Para ver todos los tipos de mensaje utiliza el comando siguiente.

```bash
ros2 interface list --only-msgs | grep geometry_msgs
```

Para utilizar cualquier mensaje de tipo ```geometry_msgs```, hay que añadir la siguiente linea en el archivo [package.xml](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/package.xml) como dependencia.

```xml
<depend>geometry_msgs</depend>
```

### [3.1.1. Twist](https://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Twist.html)

Este mensaje tiene 2 tipos de mensajes, ```linear``` y ```angular```.

- ```linear```: Es el nombre un mensaje de tipo [```Vector3```](#312-Vector3). Para acceder a este tipo de mensaje se hace de la siguiente manera: ```<VARIABLE_TWIST>.linear```.

- ```angular```: Es el nombre un mensaje de tipo [```Vector3```](#312-Vector3). Para acceder a este tipo de mensaje se hace de la siguiente manera: ```<VARIABLE_TWIST>.angular```.

En Python y en C++ se añaden la librería de esta manera:
```python
from geometry_msgs.msg import Twist
```
```cpp
#include <geometry_msgs/msg/Twist.h>
```

### [3.1.2. Vector3](https://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Vector3.html)

Este mensaje tiene 3 tipos de mensajes ```x```, ```y``` y ```z```. 

- ```x```: Es el nombre de un mensaje tipo ```float64```. Para acceder a este tipo de mensaje se hace de la siguiente manera: ```<VARIABLE_VECTOR3>.x```.
- ```y```: Es el nombre de un mensaje tipo ```float64```. Para acceder a este tipo de mensaje se hace de la siguiente manera: ```<VARIABLE_VECTOR3>.y```.
- ```z```: Es el nombre de un mensaje tipo ```float64```. Para acceder a este tipo de mensaje se hace de la siguiente manera: ```<VARIABLE_VECTOR3>.z```.

En Python y en C++ se añaden la librería de esta manera:
```python
from geometry_msgs.msg import Vector3
```
```cpp
#include <geometry_msgs/msg/vector3.hpp>
```
