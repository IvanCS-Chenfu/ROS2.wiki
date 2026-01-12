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

# 3. Incluir Nodos
## 3.1. XML
## 3.2. Python

# 4. Argumentos en Nodos
## 4.1. XML
## 4.2. Python

# 5. Otras Acciones
## 5.1. XML
## 5.2. Python

# 6. Comandos
