# Example Setup
**To check if Przecinek works properly test this code**. If it doesn't work properly then check if you have compiled your project with Przecinek properly and if you haven't messed up anything with directories.

### C
```
#include <stdio.h>
#include "head/window.h"

int main(void){
  pDebug(true);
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
  pDebug(true);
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
## pStatus / "przecinek"
`pStatus` is by default used by `przecinek` variable (*yes, I had to name it with the project's name* >.<). **It stores global variables like display parameters and mouse cursor position**.

- **przecinek.display.width** [*unsigned int*] Stores Current Display Width;
- **przecinek.display.height** [*unsigned int*] Stores Current Display Height;<br><br>
- **przecinek.cursor.x** [*unsigned int*] Stores Global Cursor X Position;
- **przecinek.cursor.y** [*unsigned int*] Stores Global Cursor Y Position;

You can access `pStatus`, thought I don't know why would you even want use it c.c

## pScreen / pCursor
Those two were only made for `pStatus` structure, thought there might be a case when you can use them.

- **display.width** [*unsigned int*];
- **display.height** [*unsigned int*];<br><br>
- **cursor.x** [*unsigned int*];
- **cursor.y** [*unsigned int*];

## pWindow
**This structure stores information about the window you create**. It's returned by `pWindowCreate( ... )` function.

- **window.ID** [*unsigned int*] Modifying it Might Break Current Session; Debug Only<br><br>
- **window.on** [*bool (semi-read-only)*] Checks if Window is On
- **window.active** [*bool (semi-read-only)*] Checks if Window is Active<br><br>
- **window.x** [*unsigned int (semi-read-only)*] Checks for Window X Position
- **window.y** [*unsigned int (semi-read-only)*] Checks for Window Y Position
- **window.width** [*unsigned int (semi-read-only)*] Checks for Window Width
- **window.height** [*unsigned int (semi-read-only)*] Checks for Window Height
- **window.mode** [*unsigned int (semi-read-only)*] Indicates Window Mode
  - Value `== 0` Makes Window Resizable and Minimizable
  - Value `== 1` Makes Window Minimizable Only
  - Value `>= 2` Disables Both
- **window.title** [*char[256] (semi-read-only)*] Checks for the Window Title
- **window.red** [*unsigned int (semi-read-only)*] Checks for the Background Color Red Value
  - Value `>= 255` Changes to `255`
- **window.green** [*unsigned int (semi-read-only)*] Checks for the Background Color Green Value
  - Value `>= 255` Changes to `255`
- **window.blue** [*unsigned int (semi-read-only)*] Checks for the Background Color Blue Value
  - Value `>= 255` Changes to `255`

> [!NOTE]
> `... (semi-read-only)` indicates, that after every `pWindowHandle( ... )` certain window value is refreshed to an actual value.

Many functions use `pWindow` as a parameter. **To properly handle windows existance on screen you should use `pWindowHandle( ... )` for every loop frame**.
> [!IMPORTANT]
> **Changing values like** `title` **or** `red/green/blue` **won't do anything**. **To actually change those values you need to use certain functions**.

# Function List
## TODO

# Old Wiki

## Creating and Manipulating Windows
To manage windows in your project, include the **{,} Przecinek Window** header file `#include "src/window.h"` at the top of your code.

### Creating Window
To create a window, simply use `pWindowCreate( ... )` function:
```
  pWindowCreate(unsigned int pWidth, unsigned int pHeight, unsigned int pMode, bool pDebugOn);
```
- `unsigned int pWidth` (default: `0`),
- `unsigned int pHeight` (default: `0`),
- `unsigned int pMode` (default: `0`):
  - value `0` makes window resizable and minimizable (`_ □ X`),
  - value `1` makes window only minimizable  (`_   X`),
  - value `>= 2` disables both (`    X`).
- `bool pDebugOn` (default: `false`):
  - value `true` prints potential errors and warnings to the console. On Windows this also opens a console window,
  - value `false` suppresses error and warning messages.

You can get all the values via:
- `bool pWindowOn()` (from: `void pWindowCreate( ... )`),
- `unsigned int pWindowWidth()` (from: `unsigned int pWidth`),
- `unsigned int pWindowHeight()` (from: `unsigned int pHeight`),
- `unsigned int pWindowMode()` (from: `unsigned int pMode`),
- `bool pDebugOn()` (from: `bool pDebugOn`).

### Changing Window Title
To change the window title use `pWindowSetTitle( ... )` function:
```
void pWindowSetTitle(const char* pTitle);
```
- `const char* pTitle` (default: `{,}`, max: `256`).

You can get the title value via `char* pWindowTitle()`.

### Changing Window Background Color
To change the window background color use `pWindowSetBackground( ... )` function:
```
void pWindowSetBackground(unsigned int pRed, unsigned int pGreen, unsigned int pBlue);
```
- `unsigned int pRed` (default: `0`):
  - value `> 255` changes to `255`.
- `unsigned int pGreen` (default: `0`):
  - value `> 255` changes to `255`.
- `unsigned int pBlue` (default: `0`):
  - value `> 255` changes to `255`.

You can get all the values via:
- `unsigned int pWindowBackgroundRed()` (from: `unsigned int pRed`),
- `unsigned int pWindowBackgroundGreen()` (from: `unsigned int pGreen`),
- `unsigned int pWindowBackgroundBlue()` (from: `unsigned int pBlue`).

## Handling Window Events
To handle events in your project, include the **{,} Przecinek Window** header file `#include "src/window.h"` at the top of your code.

### Loop Setup
When creating a window loop you should always use this code:
```
  while(pWindowOn()) {
    pEventHandle();
    if(!pWindowOn()) { break; }

    /* All your stuff to be checked or updated */
  }
```
- `while(pWindowOn()){ ... }` creates loop only if Window is properly opened,
- `pEventHandle()` handles all window events,
- `if(!pWindowOn()) { break; }` makes sure that window wasn't closed before doing your actions.

## Handling Key Events
To manage key events in your project, include the **{,} Przecinek Window** header file `#include "src/window.h"` at the top of your code.

### Key Press
To check if certain key was pressed you can use `bool pEventKeyPress( ... )`:
```
  bool pEventKeyPress(const char* pKey);
```
- `const char* pKey` (value: check **Key Codes**).

If you want to check for two pressed keys (like *Shift+A* or *RAlt+a*) you should use `pEventKeyLast( ... )`:
```
  bool pEventKeyLast(const char* pKey);
```
- `const char* pKey` (value: check **Key Codes**).

To make it work you should use something like:
```
  if(pEventKeyLast("RAlt") && pEventKeyPress("A")) { /* Do something when RAlt Key and A Key were pressed */ }
```

### Key Hold
To check if certain key is being hold you can use `bool pEventKeyHold( ... )`:
```
  bool pEventKeyHold(const char* pKey);
```
- `const char* pKey` (value: check **Key Codes**).

You can check if certain key was active via `pEventKeyLast( ... )`:
```
  bool pEventKeyLast(const char* pKey);
```
- `const char* pKey` (value: check **Key Codes**).

### More Key Events
You can check if Caps Lock is on via `bool pEventCapsOn()`.

# Key Code List
## Special Keys:
  - `"ESC"`, `"esc"` or `"Esc"` for **Escape** Key,
  - `"TAB"`, `"tab"` or `"Tab"` for **Tabulator** Key,
  - `"CAPS"`, `"caps"` or `"Caps"` for **Caps Lock** Key,
  - `"LSHIFT"`, `"lshift"` or `"LShift"` for **Left Shift** Key,
  - `"LCTRL"`, `"lctrl"` or `"LCtrl"` for **Left Control** Key,
  - `"LMOD"`, `"lmod"` or `"LMod"` for **Left Windows** Key,
  - `"LALT"`, `"lalt"` or `"LAlt"` for **Left Alt** Key,
  - `"SPACE"`, `"space"` or `"Space"` for **Space** Key,
  - `"RALT"`, `"ralt"` or `"RAlt"` for **Right Alt** Key,
  - `"RWIN"`, `"rwin"` or `"RWin"` for **Right Windows** Key,
  - `"MENU"`, `"menu"` or `"Menu"` for **Menu** Key,
  - `"RCTRL"`, `"rctrl"` or `"RCtrl"` for **Right Control** Key,
  - `"RSHIFT"`, `"rshift"` or `"RShift"` for **Right Shift** Key,
  - `"ENTER"`, `"enter"` or `"Enter"` for **Enter** Key,
  - `"BACKSPACE"`, `"backspace"` or `"Backspace"` for **Backspace** Key.
## F1-F12 Keys:
  - `"F1"` or `"f1"` for **F1** Key,
  - `"F1"` or `"f2"` for **F2** Key,
  - `"F1"` or `"f3"` for **F3** Key,
  - `"F1"` or `"f4"` for **F4** Key,
  - `"F1"` or `"f5"` for **F5** Key,
  - `"F1"` or `"f6"` for **F6** Key,
  - `"F1"` or `"f7"` for **F7** Key,
  - `"F1"` or `"f8"` for **F8** Key,
  - `"F1"` or `"f9"` for **F9** Key,
  - `"F1"` or `"f10"` for **F10** Key,
  - `"F1"` or `"f11"` for **F11** Key,
  - `"F1"` or `"f12"` for **F12** Key.
## Arrow Keys:
  - `"LARROW"`, `"larrow"` or `"LArrow"` for **Left Arrow** Key,
  - `"DARROW"`, `"darrow"` or `"DArrow"` for **Down Arrow** Key,
  - `"RARROW"`, `"rarrow"` or `"RArrow"` for **Right Arrow** Key,
  - `"UARROW"`, `"uarrow"` or `"UArrow"` for **Up Arrow** Key.
## Even More Special Keys:
  - `"PRINTSCRN"`, `"printscrn"` or `"PrintScrn"` for **Print Screen** Key,
  - `"SCROLLLOCK"`, `"scrolllock"` or `"ScrollLock"` for **Scroll Lock** Key,
  - `"PAUSEBREAK"`, `"pausebreak"` or `"PauseBreak"` for **Pause | Break** Key,
  - `"INS"`, `"ins"` or `"Ins"` for **Ins** Key,
  - `"HOME"`, `"home"` or `"Home"` for **Home** Key,
  - `"PAGEU"`, `"pageu"` or `"PageU"` for **Page Up** Key,
  - `"DEL"`, `"del"` or `"Del"` for **Delete** Key,
  - `"END"`, `"end"` or `"End"` for **End** Key,
  - `"PAGED"`, `"paged"` or `"PageD"` for **Page Down** Key.
## A-Z Keys:
  - `"Q"` or `"q"` for **Q** Key,
  - `"W"` or `"w"` for **W** Key,
  - `"E"` or `"e"` for **E** Key,
  - `"R"` or `"r"` for **R** Key,
  - `"T"` or `"t"` for **T** Key,
  - `"Y"` or `"y"` for **Y** Key,
  - `"U"` or `"u"` for **U** Key,
  - `"I"` or `"i"` for **I** Key,
  - `"O"` or `"o"` for **O** Key,
  - `"P"` or `"p"` for **P** Key,
  - `"A"` or `"a"` for **A** Key,
  - `"S"` or `"s"` for **S** Key,
  - `"D"` or `"d"` for **D** Key,
  - `"F"` or `"f"` for **F** Key,
  - `"G"` or `"g"` for **G** Key,
  - `"H"` or `"h"` for **H** Key,
  - `"J"` or `"j"` for **J** Key,
  - `"K"` or `"k"` for **K** Key,
  - `"L"` or `"l"` for **L** Key,
  - `"Z"` or `"z"` for **Z** Key,
  - `"X"` or `"x"` for **X** Key,
  - `"C"` or `"c"` for **C** Key,
  - `"V"` or `"v"` for **V** Key,
  - `"B"` or `"b"` for **B** Key,
  - `"N"` or `"n"` for **N** Key,
  - `"M"` or `"m"` for **M** Key,
## 0-9 Keys:
  - `"1"` for **1** Key,
  - `"2"` for **2** Key,
  - `"3"` for **3** Key,
  - `"4"` for **4** Key,
  - `"5"` for **5** Key,
  - `"6"` for **6** Key,
  - `"7"` for **7** Key,
  - `"8"` for **8** Key,
  - `"9"` for **9** Key,
  - `"0"` for **0** Key,
## Other Keys:
  - `"`"`:
    - without LShift: **`** Key,
    - with LShift: **~** Key.
  - `","`:
    - without LShift: **,** Key,
    - with LShift: **<** Key.
  - `"."`:
    - without LShift: **.** Key,
    - with LShift: **>** Key.
  - `"/"`:
    - without LShift: **/** Key,
    - with LShift: **?** Key.
  - `";"`:
    - without LShift: **;** Key,
    - with LShift: **:** Key.
  - `"'"`:
    - without LShift: **'** Key,
    - with LShift: **"** Key.
  - `"\\"`:
    - without LShift: **\** Key,
    - with LShift: **|** Key.
  - `"["`:
    - without LShift: **[** Key,
    - with LShift: **{** Key.
  - `"]"`:
    - without LShift: **]** Key,
    - with LShift: **}** Key.
  - `"-"`:
    - without LShift: **-** Key,
    - with LShift: **_** Key.
  - `"="`:
    - without LShift: **=** Key,
    - with LShift: **+** Key.