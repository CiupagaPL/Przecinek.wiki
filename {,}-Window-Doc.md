![Przecinek Window](https://github.com/CiupagaPL/CiupagaPL/blob/main/src/Przecinek_window.png)

# Example Setup
**To check if Przecinek works properly test this code**. If it doesn't work properly then check if you have compiled your project with Przecinek properly and if you haven't messed up anything with directories.

### C
```
#include <stdio.h>
#include "head/window.h"

int main(void){
  przecinek.debug=true;
  pWindow testWindow=pWindowCreate(1280,720,1);
  pWindowSetBackground(&testWindow,255,255,255);

  while(testWindow.on){
    pWindowHandle(&testWindow);
    if(!testWindow.on){ break; }

    if(pKeyPress("r")){
      pWindowSetBackground(&testWindow,255,0,0);
      printf("Changed Background Color to Red,\n");
      fflush(stdout);
    } if(pKeyPress("g")){
      pWindowSetBackground(&testWindow,0,255,0);
      printf("Changed Background Color to Green,\n");
      fflush(stdout);
    } if(pKeyPress("b")){
      pWindowSetBackground(&testWindow,0,0,255);
      printf("Changed Background Color to Blue,\n");
      fflush(stdout);
    }
  }

  return 0;
}
```

### C++
```
#include <iostream>
using namespace std;
#include "head/window.h"

int main(void){
  przecinek.debug=true;
  pWindow testWindow=pWindowCreate(1280,720,1);
  pWindowSetBackground(&testWindow,255,255,255);

  while(testWindow.on){
    pWindowHandle(&testWindow);
    if(!testWindow.on){ break; }

    if(pKeyPress("r")){
      pWindowSetBackground(&testWindow,255,0,0);
      cout<<"Changed Background Color to Red,\n";
      fflush(stdout);
    } if(pKeyPress("g")){
      pWindowSetBackground(&testWindow,0,255,0);
      cout<<"Changed Background Color to Green,\n";
      fflush(stdout);
    } if(pKeyPress("b")){
      pWindowSetBackground(&testWindow,0,0,255);
      cout<<"Changed Background Color to Blue,\n";
      fflush(stdout);
    }
  }

  return 0;
}
```

# Structure List
## pPrzecinek / "przecinek"
`pPrzecinek` is by default used by `przecinek` variable (*yes, I had to name it with the project's name* >.<). **It stores global variables**. **It's also used to turn on/off debug mode**. If debug mode is on, then Przecinek will print all warnings and errors to console. On Windows version it'll also open a new terminal window after `pWindowCreate()` function.

- **przecinek.debug** [*bool*] Stores Debug Mode Status<br><br>
- **przecinek.display.width** [*unsigned int*] Stores Current Display Width
- **przecinek.display.height** [*unsigned int*] Stores Current Display Height<br><br>
- **przecinek.cursor.x** [*int*] Stores Global Cursor X Position
- **przecinek.cursor.y** [*int*] Stores Global Cursor Y Position

You can access `pPrzecinek`, thought I don't know why would you even want use it c.c

## pSize / pPosition
Those two were only made for `pPrzecinek` structure, thought there might be a case when you can use them.

```
  pSize size;
  pPosition position;
```

- **size.width** [*unsigned int*]
- **size.height** [*unsigned int*]<br><br>
- **position.x** [*int*]
- **position.y** [*int*]

## pWindow
**This structure stores information about the window you create**. It's returned by `pWindowCreate( ... )` function.

- **window.ID** [*unsigned int*] Modifying it Might Break Current Session; Debug Only<br><br>
- **window.on** [*bool (semi-read-only)*] Checks if Window is On
- **window.active** [*bool (semi-read-only)*] Checks if Window is Active<br><br>
- **window.x** [*int (semi-read-only)*] Checks for Window X Position
- **window.y** [*int (semi-read-only)*] Checks for Window Y Position
- **window.width** [*unsigned int (semi-read-only)*] Checks for Window Width
- **window.height** [*unsigned int (semi-read-only)*] Checks for Window Height
- **window.mode** [*unsigned int (semi-read-only)*] Indicates Window Mode
  - Value `== 0` Makes Window Resizable and Minimizable
  - Value `== 1` Makes Window Minimizable Only
  - Value `>= 2` Disables Both
- **window.title** [*char[256] (semi-read-only)*] Checks for the Window Title<br><br>
- **window.red** [*unsigned int (semi-read-only)*] Checks for the Background Color Red Value
  - Value `>= 255` Changes to `255`
- **window.green** [*unsigned int (semi-read-only)*] Checks for the Background Color Green Value
  - Value `>= 255` Changes to `255`
- **window.blue** [*unsigned int (semi-read-only)*] Checks for the Background Color Blue Value
  - Value `>= 255` Changes to `255`

> [!NOTE]
> `... (semi-read-only)` indicates, that after every `pWindowHandle( ... )` certain window value is refreshed to an actual value.

Many functions use `pWindow` as a parameter. **To properly handle windows existance on screen you should use** `pWindowHandle( ... )` **for every loop frame**.
> [!IMPORTANT]
> **Changing values like** `title` **or** `red/green/blue` **won't do anything**. **To actually change those values you need to use certain functions**.<br>
> **Maximal lenght of** `title` **is equal to 256 chars**.

# Function List
## pWindowCreate()
**This function creates a window and returns all of its values**. You should use it after creation of `pWindow` structure. If everything worked fine then a new window should be pushed into your operating system memory.

```
pWindow window=pWindowCreate(width,height,mode);
```

- **width** [*unsigned int*] Setups Window Width
- **height** [*unsigned int*] Setups Window Height
- **mode** [*unsigned int*] Setups Window Mode
  - Value `== 0` Makes Window Resizable and Minimizable
  - Value `== 1` Makes Window Minimizable Only
  - Value `>= 2` Disables Both

> [!NOTE]
> When debug mode is enabled then it automatically creates one console window.

Every error message returned from this function indicates that no display could be found.
> [!IMPORTANT]
> **You can have maximal amount of 64 windows working at the same time**.

## pWindowSetPosition()
**This function is used to set the window position on display**.

```
pWindowSetPosition(&window,x,y);
```

- **window** [*pWindow**] Selects a Window
- **x** [*int*] Setups the Window X Position on Display
- **y** [*int*] Setups the Window Y Position on Display

**This function won't work if the window is off**.

## pWindowSetTitle()
**This function is used to set the window title**.

```
pWindowSetTitle(&window,"{,}");
```

- **window** [*pWindow**] Selects a Window
- **title** [*const char**] Setups the Window Title

**This function won't work if the window is off**.

## pWindowSetBackground()
**This function is used to set the window background color**.

```
pWindowSetBackground(&window,red,green,blue);
```

- **window** [*pWindow**] Selects Window
- **window.red** [*unsigned int*] Setups the Background Color Red Value
  - Value `>= 255` Changes to `255`
- **window.green** [*unsigned int*] Setups the Background Color Green Value
  - Value `>= 255` Changes to `255`
- **window.blue** [*unsigned int*] Setups the Background Color Blue Value
  - Value `>= 255` Changes to `255`

**This function won't work if the window is off**.

## pWindowHandle()
**This function displays window, updates it and receives global and local input**. It should be used every loop frame. When not using it window might disapear, crash or work weirdly.

```
while(window.on){
  pWindowHandle(&window);
  if(!window.on){ break; }
}
```

- **window** [*pWindow**] Selects Window to Update

This function refreshes all window values. **This function won't work if the window is off**.
## pWindowClose()
**This function is used to close window without the user input**.
```
  pWindowClose(&window);
```
**This function will return warning if the window is off**.

## pKeyPress()
**It checks if certain key is pressed for an active window**.

```
pKeyPress(key);
```

- **key** [*const char**] Selects Key to Check For

**This function will return warning if the key is invalid**.
## pKeyHold()
**It checks if certain key is being hold for an active window**.

```
pKeyHold(key);
```

- **key** [*const char**] Selects Key to Check For

**This function will return warning if the key is invalid**.
## pKeyCaps()
**It checks if caps lock key is on**.

```
pKeyCaps();
```

# Key Code List
## Special Keys
  - `"ESC"`, `"esc"` or `"Esc"` for **Escape** Key
  - `"TAB"`, `"tab"` or `"Tab"` for **Tabulator** Key
  - `"CAPS"`, `"caps"` or `"Caps"` for **Caps Lock** Key
  - `"LSHIFT"`, `"lshift"` or `"LShift"` for **Left Shift** Key
  - `"LCTRL"`, `"lctrl"` or `"LCtrl"` for **Left Control** Key
  - `"LMOD"`, `"lmod"` or `"LMod"` for **Left Windows** Key
  - `"LALT"`, `"lalt"` or `"LAlt"` for **Left Alt** Key
  - `"SPACE"`, `"space"` or `"Space"` for **Space** Key
  - `"RALT"`, `"ralt"` or `"RAlt"` for **Right Alt** Key
  - `"RWIN"`, `"rwin"` or `"RWin"` for **Right Windows** Key
  - `"MENU"`, `"menu"` or `"Menu"` for **Menu** Key
  - `"RCTRL"`, `"rctrl"` or `"RCtrl"` for **Right Control** Key
  - `"RSHIFT"`, `"rshift"` or `"RShift"` for **Right Shift** Key
  - `"ENTER"`, `"enter"` or `"Enter"` for **Enter** Key
  - `"BACKSPACE"`, `"backspace"` or `"Backspace"` for **Backspace** Key
## F1-F12 Keys
  - `"F1"` or `"f1"` for **F1** Key
  - `"F1"` or `"f2"` for **F2** Key
  - `"F1"` or `"f3"` for **F3** Key
  - `"F1"` or `"f4"` for **F4** Key
  - `"F1"` or `"f5"` for **F5** Key
  - `"F1"` or `"f6"` for **F6** Key
  - `"F1"` or `"f7"` for **F7** Key
  - `"F1"` or `"f8"` for **F8** Key
  - `"F1"` or `"f9"` for **F9** Key
  - `"F1"` or `"f10"` for **F10** Key
  - `"F1"` or `"f11"` for **F11** Key
  - `"F1"` or `"f12"` for **F12** Key
## Arrow Keys
  - `"LARROW"`, `"larrow"` or `"LArrow"` for **Left Arrow** Key
  - `"DARROW"`, `"darrow"` or `"DArrow"` for **Down Arrow** Key
  - `"RARROW"`, `"rarrow"` or `"RArrow"` for **Right Arrow** Key
  - `"UARROW"`, `"uarrow"` or `"UArrow"` for **Up Arrow** Key
## Even More Special Keys
  - `"PRINTSCRN"`, `"printscrn"` or `"PrintScrn"` for **Print Screen** Key
  - `"SCROLLLOCK"`, `"scrolllock"` or `"ScrollLock"` for **Scroll Lock** Key
  - `"PAUSEBREAK"`, `"pausebreak"` or `"PauseBreak"` for **Pause | Break** Key
  - `"INS"`, `"ins"` or `"Ins"` for **Ins** Key
  - `"HOME"`, `"home"` or `"Home"` for **Home** Key
  - `"PAGEU"`, `"pageu"` or `"PageU"` for **Page Up** Key
  - `"DEL"`, `"del"` or `"Del"` for **Delete** Key
  - `"END"`, `"end"` or `"End"` for **End** Key
  - `"PAGED"`, `"paged"` or `"PageD"` for **Page Down** Key
## A-Z Keys
  - `"Q"` or `"q"` for **Q** Key
  - `"W"` or `"w"` for **W** Key
  - `"E"` or `"e"` for **E** Key
  - `"R"` or `"r"` for **R** Key
  - `"T"` or `"t"` for **T** Key
  - `"Y"` or `"y"` for **Y** Key
  - `"U"` or `"u"` for **U** Key
  - `"I"` or `"i"` for **I** Key
  - `"O"` or `"o"` for **O** Key
  - `"P"` or `"p"` for **P** Key
  - `"A"` or `"a"` for **A** Key
  - `"S"` or `"s"` for **S** Key
  - `"D"` or `"d"` for **D** Key
  - `"F"` or `"f"` for **F** Key
  - `"G"` or `"g"` for **G** Key
  - `"H"` or `"h"` for **H** Key
  - `"J"` or `"j"` for **J** Key
  - `"K"` or `"k"` for **K** Key
  - `"L"` or `"l"` for **L** Key
  - `"Z"` or `"z"` for **Z** Key
  - `"X"` or `"x"` for **X** Key
  - `"C"` or `"c"` for **C** Key
  - `"V"` or `"v"` for **V** Key
  - `"B"` or `"b"` for **B** Key
  - `"N"` or `"n"` for **N** Key
  - `"M"` or `"m"` for **M** Key
## 0-9 Keys
  - `"1"` for **1** Key
  - `"2"` for **2** Key
  - `"3"` for **3** Key
  - `"4"` for **4** Key
  - `"5"` for **5** Key
  - `"6"` for **6** Key
  - `"7"` for **7** Key
  - `"8"` for **8** Key
  - `"9"` for **9** Key
  - `"0"` for **0** Key
## Other Keys
  - `"`"`
    - without LShift: **`** Key
    - with LShift: **~** Key
  - `","`
    - without LShift: **,** Key
    - with LShift: **<** Key
  - `"."`
    - without LShift: **.** Key
    - with LShift: **>** Key
  - `"/"`
    - without LShift: **/** Key
    - with LShift: **?** Key
  - `";"`
    - without LShift: **;** Key
    - with LShift: **:** Key
  - `"'"`
    - without LShift: **'** Key
    - with LShift: **"** Key
  - `"\\"`
    - without LShift: **\** Key
    - with LShift: **|** Key
  - `"["`
    - without LShift: **[** Key
    - with LShift: **{** Key
  - `"]"`
    - without LShift: **]** Key
    - with LShift: **}** Key
  - `"-"`
    - without LShift: **-** Key
    - with LShift: **_** Key
  - `"="`
    - without LShift: **=** Key
    - with LShift: **+** Key