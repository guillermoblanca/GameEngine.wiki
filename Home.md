¡Bienvenido!

GameEngine es un repositorio donde se trata de investigar cómo es la creación de un motor de renderizado para diferentes plataformas. Actualmente solo funciona con OpenGL. Está orientado para soportar elementos 3D pero para agilizar las mejoras del motor se continuará con 2D.

Para descargar el proyecto es necesario tener Visual Studio v2017. 

1. Descargar repositorio con los submodulos

> git clone --recursive https://github.com/guillermoblanca/GameEngine.git

2. Ejecutar el archivo GenerateProject

3. Abrir visual studio e indicar que el proyecto de inicio es Sandbox

4. Compilar

5. ¡Ya está listo!

***

> Actualmente desarrollo ciertas features en mi tiempo libre. La escena que hay en la rama principal contiene los últimos avances del proyecto.

Features incorporadas:

* Sistema de eventos configurables
* Editor sencillo
* Importar texturas (formato png)
* Importar obj (WIP)
* Creación de planos y cubos en runtime
* Sistema de shaders
* Funciones de easing
* Librería de matemáticas
* Función LookAt
* Cámara en perspectiva

***

**Próximas Features**

* Mejoras en el editor
* Camara en ortográfica
* Arquitectura por componentes
* Iluminación
* Esferas
* Importar obj (refactorización)
* Material editor

***

Controles de la cámara:

* Rueda del ratón: Zoom in/zoom out
* Botón secundario: para desplazar tanto en X como en Y. 
* Alt + Botón primario: Permite rotar la cámara desde el punto de pivote. 
