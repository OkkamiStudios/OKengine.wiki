# Input

Input es el sistema de entrada del GameEngine, se usa a traves de la libreria principal "OKengine".




## KeycodePress

Ejemplo
```
Input::KeycodePress(OK_Key_Space);
```
esta funcion devuelve "true" de manera continua si se mantiene presionada la tecla que esta entre los parentesis, en ejemplo es el espacio

### Ejemplo de uso de KeycodePress

En el ejemplo se imprime en consola un texto de manera repetida mientras la tecla espacio este siendo presionada

```
#include <iostream>
#include <OKengine/OKengine.h>

int main() {
    int width = 800;
    int height = 600;
    std::string title = "Ejemplo Input";
    std::string backend = OpenGL; 
    bool vsync = true;
    int fpsLimit = 60;

    Window window(width, height, title, backend, vsync, fpsLimit);

    // Inicializa la ventana
    if (!window.init()) {
        std::cerr << "No se pudo inicializar la ventana." << std::endl;
        return -1;
    }
    
    while (!window.shouldClose()) {
        // Limpia el buffer de color y profundidad
        window.initDraw();

        if (Input::KeycodePress(OK_Key_Space)) {
            std::cout << "Se presiono el espacio";
        }
        window.endDraw();
    }
    return 0;
}

```

## KeycodeFrame
Ejemplo
```
Input::KeycodeFrame(OK_Key_M);
```
esta funcion devuelve "true" solo en el frame en el que se presiona la tecla que esta entre los parentesis, en ejemplo es la tecla "M"

### Ejemplo de uso de KeycodeFrame

En este ejemplo se usa la tecla M y KeycodeFrame para imprimir en consola un texto al presionar la M, el texto solo se imprimira una vez por cada vez que se presione la M aun y estando en un bucle

```
#include <iostream>
#include <OKengine/OKengine.h>

int main() {
    int width = 800;
    int height = 600;
    std::string title = "Ejemplo Input";
    std::string backend = OpenGL; 
    bool vsync = true;
    int fpsLimit = 60;

    Window window(width, height, title, backend, vsync, fpsLimit);

    // Inicializa la ventana
    if (!window.init()) {
        std::cerr << "No se pudo inicializar la ventana." << std::endl;
        return -1;
    }
    
    while (!window.shouldClose()) {
        // Limpia el buffer de color y profundidad
        window.initDraw();

        if (Input::KeycodeFrame(OK_Key_M)) {
            std::cout << "Se presiono M";
        }
        window.endDraw();
    }
    return 0;
}

```

## 