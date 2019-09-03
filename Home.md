Welcome to the SWTI wiki!

The SWTI Library is made out of 4 parts
* [Cursor](https://github.com/ThomasBig/SWTI/wiki/Cursor) which is used for printing colorful text on screen
* [Keyboard](https://github.com/ThomasBig/SWTI/wiki/Keyboard) which is used for detecting user keyboard input
* [Mouse](https://github.com/ThomasBig/SWTI/wiki/Mouse) which is used for detecting user mouse input
* [Window](https://github.com/ThomasBig/SWTI/wiki/Window) which is used for resizing window

These four objects have in total about [40 methods](https://github.com/ThomasBig/SWTI/blob/master/swti/swti.h) to interact with them.

### Start the application example
This code writes on screen a yellow text and when a colors it when mouse hovers over it.
``` c++
Window.hideBlinking();
Window.hideSelection();

while(!Keyboard.get(VK_ESCAPE))
{
  if (Mouse.getRows() == 2) Cursor.setColor(LIGHTGREEN);
  else Cursor.setColor(YELLOW);

  Cursor.setPosition(5,2);
  std::cout << "Start the application";
  Keyboard.wait(30);
}
```

### Complex example
This code creates simple drawing app. It paints when a mouse left button is pressed.
```c++
int mx, my;
Window.hideBlinking();
Window.hideScrollbars();
Window.hideSelection();

while(!Keyboard.get(VK_ESCAPE))
{
  mx = Mouse.getColumns();
  my = Mouse.getRows();
  if (Keyboard.get(VK_LBUTTON))
    if (mx > 0 && my > 0 && mx < Window.getColumns() && my < Window.getRows())
      Cursor.printChar(mx,my,'o',LIGHTBLUE);
}
```