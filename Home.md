# 🤖 ROS 2 — Fundamentos y desarrollo

Esta wiki enseña ROS 2 como plataforma de software para construir aplicaciones robóticas distribuidas. Parte del modelo de nodos y paquetes, avanza por comunicación y configuración, y termina con ejecución, TF2 y herramientas de observabilidad.

La referencia práctica es la instalación local **ROS 2 Jazzy** indicada por el proyecto. Los ejemplos completos, ejercicios, figuras y vídeos se producirán después de aceptar esta versión teórica; los TODO de las hojas describen qué falta y para qué servirá.

## 🎯 Qué encontrarás

- **Fundamentos y desarrollo:** arquitectura, entorno, workspaces, paquetes, nodos e interfaces.
- **Comunicación y configuración:** topics, QoS, services, actions, parámetros, nombres, remapping y Launch.
- **Ejecución y observabilidad:** executors, ciclo de vida, tiempo ROS, TF2, RViz2, rosbag2, pruebas y diagnóstico.

Esta wiki no es un curso de navegación autónoma, manipulación, control ni simulación. Nav2, MoveIt 2, `ros2_control`, Gazebo y los modelos URDF/Xacro se explican en sus repositorios correspondientes; aquí se desarrollan los conceptos generales de ROS 2 que esas aplicaciones reutilizan.

## 🧭 Explorar la wiki

| Tema | Qué aprenderás | Nivel | Hoja principal |
|---|---|---|---|
| 📦 Fundamentos y desarrollo con ROS 2 | Entender el grafo, activar Jazzy y crear nodos, interfaces y paquetes en C++ y Python. | Inicial–intermedio | [Abrir](Fundamentos-y-desarrollo-con-ROS-2) |
| 📡 Comunicación y configuración de aplicaciones | Elegir mecanismos de comunicación y configurar nodos y aplicaciones. | Inicial–avanzado | [Abrir](Comunicacion-y-configuracion-de-aplicaciones) |
| 🧭 Ejecución avanzada y observabilidad de ROS 2 | Entender callbacks, tiempo y TF2; visualizar, registrar, probar y diagnosticar aplicaciones. | Intermedio–avanzado | [Abrir](Ejecucion-avanzada-y-observabilidad-de-ROS-2) |

## 🧠 Mapa global de conocimiento

```mermaid
flowchart LR
  F["Fundamentos y desarrollo"] --> C["Comunicación y configuración"]
  F --> E["Ejecución avanzada y observabilidad"]
  C --> E
  E --> N["Repositorios de aplicación"]
  N -->|"referencian los fundamentos ROS 2"| F
```

Los nodos se organizan en paquetes; sus interfaces definen los datos que intercambian. Topics, services y actions forman la aplicación; parámetros y Launch la configuran. Executors y herramientas permiten observar y razonar sobre su ejecución.

## 📚 Ruta de lectura

1. Empieza por [Fundamentos y desarrollo](Fundamentos-y-desarrollo-con-ROS-2) para conocer el modelo y crear nodos.
2. Sigue con [Comunicación y configuración](Comunicacion-y-configuracion-de-aplicaciones) para conectar y parametrizar esos nodos.
3. Termina con [Ejecución avanzada y observabilidad](Ejecucion-avanzada-y-observabilidad-de-ROS-2) para comprender el runtime, TF2, visualización y diagnóstico.

Cada tema termina con un Trabajo Final teórico integrador. Sus paquetes, ejercicios y demostraciones prácticas quedan pendientes para la fase posterior a la aceptación de esta primera versión.

## 🔗 Conexiones con otras wikis

| Repositorio | Relación |
|---|---|
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | C++ general, CMake, depuración y multithreading; ROS 2 explica sus propias APIs y executors. |
| [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) | Simulación, modelos y puente Gazebo–ROS 2. |
| [Modelado 3D](https://github.com/IvanCS-Chenfu/Modelado-3D/wiki) | Modelos y formatos de descripción que RViz2 u otras herramientas pueden consumir. |
| Navegación autónoma, Controladores y Manipulator-Robot | Aplicaciones que se apoyan en esta base; se enlazarán cuando sus páginas pertinentes estén disponibles. |

## 🛠️ Recursos pendientes

- **Código C++ y Python:** implementar ejemplos y pruebas equivalentes por subapartado, además de casos cruzados en los que nodos de ambos lenguajes se comuniquen.
- **Diagramas:** mostrar arquitectura, flujos de comunicación, planificación de callbacks y árboles TF2 allí donde ayuden a distinguir conceptos.
- **Vídeos:** demostrar compilación, ejecución e inspección de aplicaciones ROS 2; las grabaciones quedan a cargo del usuario.

## 🌐 Accesos

- [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
