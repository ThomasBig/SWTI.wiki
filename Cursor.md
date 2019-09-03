Cursor is used to prints text on screen. You can change the position and color of cursor.

![Cursor showcase](https://i.imgur.com/yPnCwQG.gif)

This showcase was created using following code
```c++
#include <iostream>
#include "swti/swti.cpp"

const Color colors[] = {BLACK, BLUE, GREEN, CYAN, RED, MAGENTA, YELLOW, LIGHTGRAY,
  DARKGRAY, LIGHTBLUE, LIGHTGREEN, LIGHTCYAN, LIGHTRED, LIGHTMAGENTA, LIGHTYELLOW, WHITE};

int main()
{
  Cursor.setFontSize(50);
  Window.hideBlinking();
  for (int i = 0; i < 16; i++)
  {
    Cursor.setColor(colors[i]);
    Cursor.setPosition(rand() % 20, rand() % 5);
    std::cout << "Colorful text" << std::endl;
    Sleep(500);
  }
}
```

It can change color to one of the following 16 different colors.
![cursor colors](https://i.imgur.com/WDbGTLZ.png)

Cursor writes in console window all text. Most important functions are SetPosition, SetColor, clearScreen. Following example writes colorful *Hello world* on screen on specified position.
```c++
Cursor.setPosition(5,2);
Cursor.setColor(YELLOW);
std::cout << "Hello world!" << std::endl;
```
