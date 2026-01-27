# Índice

- [1. Qué Es](#1-Qué-Es)

- [2. Crear Archivo](#2-Crear-Archivo)
   - [2.1. XML](#21-XML)
   - [2.2. Python](#22-Python)

- [3. Incluir Nodos](#3-Incluir-Nodos)
   - [3.1. XML](#31-XML)
   - [3.2. Python](#32-Python)

- [4. Argumentos en Nodos](#4-Argumentos-en-Nodos)
   - [4.1. XML](#41-XML)
   - [4.2. Python](#42-Python)

- [5. Otras Acciones](#5-Otras-Acciones)
   - [5.1. XML](#51-XML)
   - [5.2. Python](#52-Python)

- [6. Comandos](#6-Comandos)

# 1. Qué Es
Un archivo ```.launch``` es aquel que realiza una lista de acciones seguidas. La acción más común es lanzar un nodo, por ello llamando a un solo archivo ```.launch``` se pueden llamar a todos los nodos que queramos a la vez sin tener que poner ```ros run ...``` varias veces.


# 2. Crear Archivo
## 2.1. XML
La extensión del archivo será ```<NOMBRE_LAUNCH>.launch.xml```. Este tipo de launch es más intuitivo pero menos potente que el realizado en python. 

Este archivo se creará dentro de un directorio llamado ```/launch``` en el interior de cualquiera de los dos paquetes (python o c++).

<p align="center">
   <img width="157" height="228" alt="image" src="https://github.com/user-attachments/assets/c378c078-909b-4d63-82d1-846fc3fbe7f0" />
   <img width="161" height="243" alt="image" src="https://github.com/user-attachments/assets/62876b79-5b37-46d2-b1b1-2ddd28ad0fa3" />
</p>

Para añadir el directorio ```/launch``` al paquete se necesitará lo siguiente:

- Archivo [CMakeList](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/CMakeLists.txt) (paquete C++)
```txt
install(DIRECTORY 
  launch

  DESTINATION share/${PROJECT_NAME}
)
```

- Archivo [setup](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/setup.py) (paquete Python)
Dentro de ```data_files[<>]``` (dentro de ```setup(<>)```), se debe incluir la línea:
```python
(os.path.join('share', package_name, 'launch'), glob('launch/*.launch.*')),
```
Para ello son necesarias las siguientes librerías:
```python
import os
from glob import glob
```

Los archivos ```.launch.xml``` tienen el siguiente formato:
```xml
<launch>
   <!-- CUERPO -->
</launch>
```

## 2.2. Python

La extensión del archivo será ```<NOMBRE_LAUNCH>.launch.py```. Este archivo es más potente que el XML.

Este archivo se creará dentro de un directorio llamado ```/launch``` en el interior de cualquiera de los dos paquetes (python o c++).

<p align="center">
   <img width="161" height="243" alt="image" src="https://github.com/user-attachments/assets/858f295f-1e2b-49ef-86a6-a79a98c600f8" />
   <img width="159" height="226" alt="image" src="https://github.com/user-attachments/assets/bbde5d17-2ca0-4a3a-89c0-2751b898e413" />
</p>

Para añadir el directorio ```/launch``` al paquete se necesitará lo siguiente:

- Archivo CMakeList (paquete C++)
```txt
install(DIRECTORY launch
  DESTINATION share/${PROJECT_NAME}
)
```

- Archivo setup (paquete Python)
Dentro de ```data_files[<>]``` (dentro de ```setup(<>)```), se debe incluir la línea:
```python
(os.path.join('share', package_name, 'launch'), glob('launch/*.launch.*')),
```
Para ello son necesarias las siguientes librerías:
```python
import os
from glob import glob
```

Los archivos ```.launch.py``` tienen el siguiente formato:
```xml
from launch import LaunchDescription

def generate_launch_description():
    return LaunchDescription([])
```

# 3. Incluir Nodos
## 3.1. XML
Para incluir varios nodos se escribe lo siguiente:
```xml
<launch>
    <node pkg="<NOMBRE_PAQUETE>" exec="<NOMBRE_EJECUTABLE>" name="<NOMBRE_NODO>"/>
    <!-- Repetir para cada nodo que queramos ejecutar -->
</launch>
```

Para que el nodo muestre mensajes por la terminal se puede poner ```output="screen"```.

Aquí se muestra un [ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.xml)

## 3.2. Python
Para incluir varios nodos se escribe lo siguiente:
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    <NOMBRE1> = Node(
                     package='<NOMBRE_PAQUETE>',
                     executable='<NOMBRE_EJECUTABLE>',
                     name='<NOMBRE_NODO>'
                    )

    return LaunchDescription([<NOMBRE1>])
```

Para que el nodo muestre mensajes por la terminal se puede poner ```output='screen'```.

Aquí se muestra un [ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.py)

# 4. Argumentos en Nodos
## 4.1. XML
Al igual que con los parámetro, al llamar al "launch" se le pueden añadir parámetros (se explica como hacerlo en [6. Comandos](#6-Comandos)). Estos argumentos tienen que declararse al principio.

```xml
<launch>
    <arg name="<NOMBRE_ARGUMENTO_1>" default="<VALOR_POR_DEFECTO_1>"/>
    <arg name="<NOMBRE_ARGUMENTO_2>" default="<VALOR_POR_DEFECTO_2>"/>

    <!-- CUERPO -->
</launch>
```

Finalmente se podrá usar su valor utilizando:
```xml
$(var <NOMBRE_ARGUMENTO_1>)
$(var <NOMBRE_ARGUMENTO_2>)
```

## 4.2. Python
Al igual que con los parámetro, al llamar al "launch" se le pueden añadir parámetros (se explica como hacerlo en [6. Comandos](#6-Comandos)). Estos argumentos tienen que declararse al principio y se usarán de la siguiente manera.

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node

def generate_launch_description():
    NOMBRE_ARGUMENTO_1 = LaunchConfiguration('NOMBRE_ARGUMENTO_1')
    NOMBRE_ARGUMENTO_2 = LaunchConfiguration('NOMBRE_ARGUMENTO_2')

    declare = [
        DeclareLaunchArgument('NOMBRE_ARGUMENTO_1', default_value='<VALOR_POR_DEFECTO_1>'),
        DeclareLaunchArgument('NOMBRE_ARGUMENTO_2', default_value='<VALOR_POR_DEFECTO_2>'),
    ]

    # CUERPO
   
    return LaunchDescription([])
```

# 5. Otras Acciones
## 5.1. XML
- Utilizar Valores como Argumentos de Entrada
Dentro de ```<node ... />``` poner ```args = "<VALOR_ARGUMENTO_1> <VALOR_ARGUMENTO_2>"```. Aquí se muestra un [ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.xml)
- Utilizar Parámetros
Separar ```<node ... />``` por ```<node ... > ... </node>```. En el segundo ```...``` poner: ```<param name="<NOMBRE_PARAMETRO_1>" value="<VALOR_PARAMETRO_1>"/>```. Aquí se muestra un [ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.xml)
- Utilizar YAML
Separar ```<node ... />``` por ```<node ... > ... </node>```. En el segundo ```...``` poner: ```<rosparam file="$(find-pkg-share <NOMBRE_PAQUETE>)/config/<NOMBRE_YAML>.yaml"/>```. Aquí se muestra un [ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.xml)



- Remapear tópicos
```<remap from="..." to="..."/>```
- Grupos y Namespace
```<group> <push-ros-namespace .../> ... </group>```
- Reutilizar otro Launch
```<include file="..."> ... </include>```
- Condiciones
```if="..."``` o ```unless="..."```
- Control del Log y Salida
```output="screen"``` y ```args="--ros-args --log-level ..."```
- Ejecutar Procesos que no son nodos ROS
(según soporte) acciones para ejecutar procesos externos
- Temporizadores (arranque retrasado)
más limitado; no es tan común/ergonómico
- Eventos (reaccionar cuando algo pasa)
"cuando este proceso termine, lanza otro"
"si muere X, apaga todo"
"cuando arranque X, imprime algo"
en XML normalmente limitado
- Lifecycle nodes (gestionar estados)
posible en casos, pero Python suele ser la vía práctica cuando hay lógica.
- Componentes/Composable Nodes (composición en un proceso)
existe soporte en ROS 2, pero de nuevo Python suele ser más flexible para componer dinámicamente.
- Variables de Entorno y Configuración del Sistema
se puede (con acciones de set env si están disponibles)
- Resolución de Rutas y "Subtitutions"
```$(find-pkg-share pkg)``` y ```$(var ...)```

## 5.2. Python
- Utilizar Valores como Argumentos de Entrada
Dentro de ```Node()``` poner ```arguments=[<VALOR_ARGUMENTO_1>, <VALOR_ARGUMENTO_2>],``` Aquí se muestra un [ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.py)
- Utilizar Argumentos como Argumentos de Entrada
A demás, en ```return LaunchDescriprion([])```, hay que poner ```declare + <NOMBRE>```. Aquí se muestra un [ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.py)
- Utilizar Parámetros
Dentro de ```Node()``` poner ```parameters= [{ '<NOMBRE_PARAMETRO_1>': "<VALOR_PARAMETRO_1>" }],``` Aquí se muestra un [ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.py)
- Utilizar YAML
Dentro de ```def generate_launch_description():``` poner ```params_file = PathJoinSubstitution  ([FindPackageShare('paquete_cpp'), 'config', 'params.yaml'])```. Dentro de ```Node()``` poner ```parameters= [params_file]```. Aquí se muestra un [ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/launch/launch.launch.py)



- Remapear tópicos
```remappings=[('from','to')]```
- Grupos y Namespace
```GroupAction([PushRosNamespace(...), ...])``` o ```namespace='robot1'``` en cada ```Node```.
- Reutilizar otro Launch
```IncludeLaunchDescription(...)```
- Condiciones
```condition=IfCondition(...)``` o ```UnlessCondition(...)```
- Control del Log y Salida
```output='screen'```, ```emulate_tty=True```, ```arguments=[...]```
- Ejecutar Procesos que no son nodos ROS
```ExecuteProcess(cmd=[...])```
- Temporizadores (arranque retrasado)
```TimerAction(period=3.0, actions=[...])```
- Eventos (reaccionar cuando algo pasa)
"cuando este proceso termine, lanza otro"
"si muere X, apaga todo"
"cuando arranque X, imprime algo"
```RegisterEventHandler```, ```OnProcessStart```, ```OnProcessExit```
- Lifecycle nodes (gestionar estados)
puedes orquestar activación/configuración con acciones y eventos (muy usado en stacks tipo Nav2)
- Componentes/Composable Nodes (composición en un proceso)
```ComposableNodeContainer``` + ```ComposableNode```
- Variables de Entorno y Configuración del Sistema
```SetEnvironmentVariable(name=..., value=...)```
- Resolución de Rutas y "Subtitutions"
```FindPackageShare```, ```PathJoinSubstitution```, ```LaunchConfiguration```

# 6. Comandos
- ```ros2 launch <NOMBRE_PAQUETE> <NOMBRE_LAUNCH>.launch.<py/xml>```: Lanza el archivo ```.launch``` con todas las acciones que tenga.
- ```ros2 launch <NOMBRE_PAQUETE> <NOMBRE_LAUNCH>.launch.<py/xml> <NOMBRE_ARGUMENTO_i>:=<VALOR_ARGUMENTO_i>```: Lanza el archivo ```.launch``` con valores diferentes de los argumentos. Se puede poner más de un argumento.