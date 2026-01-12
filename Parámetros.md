# Índice

- [1. Qué Son](#1-Qué-Son)

- [2. Crear Nodos](#2-Crear-Nodos)
   - [2.1. C++](#21-C)
   - [2.2. Python](#22-Python)

- [3. Datos Permitidos](#3-Datos-Permitidos)

- [4. Archivo de Parámetros](#4-Archivo-de-Parámetros)
   - [4.1. Creación](#41-Creación)
   - [4.2. Uso](#42-Uso)

- [5. Comandos](#5-Comandos)


# 1. Qué Son
Los parámetros son valores de un nodo ROS2 los cuales el usuario puede cambiar arbitrariamente en el momento en el que llama al nodo.

Si el usuario llama al nodo de forma normal, el nodo utiliza un valor "por defecto" en dicha variable. Si el usuario le da un valor nuevo al parámetro, el nodo utilizará el valor dado por el usuario.

Se pueden utilizar archivos de parámetros con el fin de guardar todos los parámetros. Esto se realiza con el fin de dar al nodo una gran cantidad de parámetros.

# 2. Crear Nodos
## 2.1. C++
Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#2-Nodo-C) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/parametros.cpp), nuestro nodo utilizará parámetros y los imprimirá por pantalla. En cuanto a los parámetros no se puede utilizar cualquier tipo de dato, solo los [permitidos](#3-Datos-Permitidos)

Una vez creado el nodo, declaramos el parámetro en la parte ```public:``` de la clase. En esta declaración se explicará el tipo de dato (```<std::string>```), el nombre del parámetro (```nombre_parametro```) y el valor predeterminado (```valor_por_defecto_cpp```). 

```c
// Declarar parámetro (tipo, nombre, valor por defecto)
this->declare_parameter<std::string>("nombre_parametro", "valor_por_defecto_cpp");
```

El valor predeterminado será el valor del parámetro si al llamar al nodo, no se le dice el valor nuevo de parámetro. 

Crearemos una variable en la cual guardaremos el valor del parámetro (ya sea el predeterminado u otro). Hay que volver a añadir el tipo de dato (```.as_string()```).

```c
// Obtener parámetro (decir tipo)
std::string valor = this->get_parameter("nombre_parametro").as_string();
```

Ya podríamos usar el valor del parámetro en nuestro nodo de ROS2.

Para llamar al nodo añadiéndole un parámetro, ir a la sección de [comandos](#5-Comandos)
- Sin Parámetros
<p align="center">
   <img width="889" height="26" alt="image" src="https://github.com/user-attachments/assets/b53d5405-7fba-4c6d-9d7d-cdc509d1f60e" />
</p>

- Con Parámetros (parámetro dado: "hola_desde_terminal_cpp")
<p align="center">
   <img width="892" height="23" alt="image" src="https://github.com/user-attachments/assets/472143c9-8088-46f3-a5e1-6f8fd85da92d" />
</p>

## 2.2. Python
Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#3-Nodo-Python) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/parametros.py), nuestro nodo utilizará parámetros y los imprimirá por pantalla. En cuanto a los parámetros no se puede utilizar cualquier tipo de dato, solo los [permitidos](#3-Datos-Permitidos)

Una vez creado el nodo, declaramos el parámetro en función de la clase. En esta declaración se explicará el nombre del parámetro (```nombre_parametro```) y el valor predeterminado (```valor_por_defecto_py```). 

```python
# Declarar parámetro (nombre, valor por defecto)
self.declare_parameter("nombre_parametro", "valor_por_defecto_py")
```

El valor predeterminado será el valor del parámetro si al llamar al nodo, no se le dice el valor nuevo de parámetro. 

Crearemos una variable en la cual guardaremos el valor del parámetro (ya sea el predeterminado u otro).

```python
# Obtener parámetro
valor = self.get_parameter("nombre_parametro").value
```

Ya podríamos usar el valor del parámetro en nuestro nodo de ROS2.

Para llamar al nodo añadiéndole un parámetro, ir a la sección de [comandos](#5-Comandos)
- Sin Parámetros
<p align="center">
   <img width="897" height="23" alt="image" src="https://github.com/user-attachments/assets/15823e9e-4dbf-4649-bae9-682d3efd1bfe" />
</p>

- Con Parámetros (parámetro dado: "hola_desde_terminal_py")
<p align="center">
   <img width="907" height="23" alt="image" src="https://github.com/user-attachments/assets/c19be241-ddac-4675-af7a-1f33bfbcd16e" />
</p>

# 3. Datos Permitidos
En el uso de parámetros no están permitidos los mensajes de ROS2. Solo están permitidos los siguientes.

## 3.1. BOOL
- C++
```cpp
this->declare_parameter<bool>("param_bool", true);
bool valor = this->get_parameter("param_bool").as_bool();
```
- Python
```pyhton
self.declare_parameter("param_bool", True)
valor = self.get_parameter("param_bool").value
```
## 3.2. INT
- C++
```cpp
this->declare_parameter<int>("param_int", 10);
int valor = this->get_parameter("param_int").as_int();
```
- Python
```pyhton
self.declare_parameter("param_int", 10)
valor = self.get_parameter("param_int").value
```
## 3.3. DOUBLE
- C++
```cpp
this->declare_parameter<double>("param_double", 0.5);
double valor = this->get_parameter("param_double").as_double();
```
- Python
```pyhton
self.declare_parameter("param_double", 0.5)
valor = self.get_parameter("param_double").value
```
## 3.4. STRING
- C++
```cpp
this->declare_parameter<std::string>("param_string", "hola");
std::string valor = this->get_parameter("param_string").as_string();
```
- Python
```pyhton
self.declare_parameter("param_string", "hola")
valor = self.get_parameter("param_string").value
```
## 3.5. ARRAYS
- C++
```cpp
this->declare_parameter<std::vector<bool>>("param_bool_array", {true, false});
auto valor1 = this->get_parameter("param_bool_array").as_bool_array();

this->declare_parameter<std::vector<int>>("param_int_array", {1, 2, 3});
auto valor2 = this->get_parameter("param_int_array").as_int_array();

this->declare_parameter<std::vector<double>>("param_double_array", {0.1, 0.2});
auto valor3 = this->get_parameter("param_double_array").as_double_array();

this->declare_parameter<std::vector<std::string>>("param_string_array", {"a", "b"});
auto valor4 = this->get_parameter("param_string_array").as_string_array();
```
- Python
```pyhton
self.declare_parameter("param_bool_array", [True, False])
valor1 = self.get_parameter("param_bool_array").value

self.declare_parameter("param_int_array", [1, 2, 3])
valor2 = self.get_parameter("param_int_array").value

self.declare_parameter("param_double_array", [0.1, 0.2])
valor3 = self.get_parameter("param_double_array").value

self.declare_parameter("param_string_array", ["a", "b"])
valor4 = self.get_parameter("param_string_array").value
```

# 4. Archivo de Parámetros
## 4.1. Creación
Dentro del paquete de ROS2, se creará el directorio ```/config```. En este directorio se encontrarán los archivos ```.yaml``` los cuales tendrán parámetros que los nodos podrán utilizar.

<p align="center">
   <img width="137" height="245" alt="image" src="https://github.com/user-attachments/assets/34469a86-684a-4a79-a036-afcdfa5e20c2" />
   <img width="142" height="267" alt="image" src="https://github.com/user-attachments/assets/b5e5a148-7b6a-4b67-8915-5d2c206f15d4" />
</p>

## 4.2. Uso
Dentro de cada archivo deberemos decir a qué nodo pertenecen los parámetros, el nombre de los parámetros y el valor de la siguiente manera:

```yaml
<NOMBRE_NODO_1>:
   ros_parameters:
      <NOMBRE_PARAMETRO_1>: <VALOR_PARAMETRO_1>
      <NOMBRE_PARAMETRO_2>: <VALOR_PARAMETRO_2>
      <NOMBRE_PARAMETRO_3>: <VALOR_PARAMETRO_3>

<NOMBRE_NODO_2>:
   ros_parameters:
      <NOMBRE_PARAMETRO_1>: <VALOR_PARAMETRO_1>
      <NOMBRE_PARAMETRO_2>: <VALOR_PARAMETRO_2>
      <NOMBRE_PARAMETRO_3>: <VALOR_PARAMETRO_3>
```

Si queremos que algún parámetro sirva para todos los nodos, en el campo ```<NOMBRE_NODO_i>``` se pondrá ```/**```

Con el fin de agrupar datos, se pueden poner puntos como en el [siguiente ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/config/params.yaml).

```yaml
nombre_parametros_cpp:
  ros__parameters:
    nombre_parametro: "hola_desde_yaml_cpp"

    letras.parametro_uno: "bamboleiro"
    letras.parametro_dos: "%"

    numeros.parametro_uno: true
    numeros.parametro_dos: 4
    numeros.parametro_tres: 0.5

    array.palabras.parametro_uno: ["a", "b"]
    array.palabras.parametro_dos: ["hola", "bamboleiro"]
    array.numeros.parametro_uno: [true, false]
    array.numeros.parametro_dos: [1, 2, 3]
    array.numeros.parametro_tres: [0.1, 0.2]
```

Para llamar al nodo utilizando un archivo ```.yaml```, ir a la sección de [comandos](#5-Comandos)
- Sin Parámetros
<p align="center">
   <img width="889" height="26" alt="image" src="https://github.com/user-attachments/assets/b53d5405-7fba-4c6d-9d7d-cdc509d1f60e" />
</p>

- Con Parámetros (parámetro dado: "hola_desde_yaml_cpp")
<p align="center">
   <img width="860" height="24" alt="image" src="https://github.com/user-attachments/assets/bb22df5d-c596-4ff5-b86c-02abec71e644" />
</p>

## 4.3. Descripciones
A los parámetros se le pueden poner descripciones. Estas descripciones pueden decir:
- Tipo
- Descripción
- Rango
- Valores permitidos
- Si es de solo lectura

Los siguientes ejemplos hacen que solo se permitan enteros (```step = 1```) y que el rango sea de [1, 100].

```cpp
rcl_interfaces::msg::ParameterDescriptor descriptor;

descriptor.description = "Frecuencia de ejecución";
descriptor.integer_range.resize(1);
descriptor.integer_range[0].from_value = 1;
descriptor.integer_range[0].to_value = 100;
descriptor.integer_range[0].step = 1;
descriptor.read_only = true;

this->declare_parameter<int>("rate_hz", 10, descriptor);
```

```python
from rcl_interfaces.msg import ParameterDescriptor, IntegerRange

descriptor = ParameterDescriptor(
    description="Frecuencia de ejecución",
    read_only=True,
    integer_range=[
        IntegerRange(from_value=1, to_value=100, step=1)
    ]
)

self.declare_parameter("rate_hz", 10, descriptor)
```

Hay métodos para validar dentro del nodo valores permitidos de los parámetros (que no ocurra un error si el valor no es válido) utilizando la función "callback" de los parámetros (```this->set_on_parameters_set_callback([](const std::vector<rclcpp::Parameter> & params)``` o ```def param_callback(self, params):```)
# 5. Comandos
- ```ros2 run <NOMBRE_PAQUETE> <NOMBRE_EJECUTABLE> --ros-args -p <NOMBRE_PARAMETRO>:=<VALOR_PARAMETRO>```: Dar un nuevo valor a un parámetro de un nodo.
- ```ros2 run <NOMBRE_PAQUETE> <NOMBRE_EJECUTABLE> --ros-args --params-file $(ros2 pkg prefix --share <NOMBRE_PAQUETE>)/config/<NOMBRE_YAML>.yaml```: Dar un archivo ```.yaml``` a un nodo para que obtenga todos sus parámetros.
- ```ros2 param delete <NOMBRE_NODO> <NOMBRE_PARAMETRO>```: Borra un parámetro de un nodo.
- ```ros2 param describe <NOMBRE_NODO> <NOMBRE_PARAMETRO>```: Devuelve una pequeña descripción del parámetro (tipo, rango, valores permitidos...)
- ```ros2 param dump <NOMBRE_NODO> > <NOMBRE_YAML>.yaml```: Guarda los valores actuales de los parámetros de un nodo en un archivo ```.yaml``` 
- ```ros2 param get <NOMBRE_NODO> <NOMBRE_PARAMETRO>```: Devuelve el valor de el parámetro elegido.
- ```ros2 param list```: Devuelve el listado de todos los parámetros de los nodos activos.
- ```ros2 param load <NOMBRE_NODO> > <NOMBRE_YAML>.yaml```: Carga los parámetros de un archivo ```.yaml``` en un nodo activo. 
- ```ros2 param set <NOMBRE_NODO> <NOMBRE_PARAMETRO> <VALOR_PARAMETRO>```: Da un valor diferente al parámetro elegido