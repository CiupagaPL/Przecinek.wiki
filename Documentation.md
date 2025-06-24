## Creating and Manipulating Windows
To manage windows in your project, include the **{,} Przecinek Window** header file `#include "src/window.h"` at the top of your code.

### Creating Window
To create a window, simply use `pWindowCreate()` function:
```
  pWindowCreate(unsigned int pWidth, unsigned int pHeight, unsigned int pMode, bool pDebugOn);
```
- `unsigned int pWidth` (default: `0`),
- `unsigned int pHeight` (default: `0`),
- `unsigned int pMode` (default: `0`):
  - value `0` makes window resizable and minimizable (`_ □ X`),
  - value `1` makes window only minimizable  (`_   X`),
  - value `>= 2` disables both (`    X`),
- `bool pDebugOn` (default: `false`):
  - value `true` prints potential errors and warnings to the console. On Windows this also opens a console window,
  - value `false` suppresses error and warning messages.

### Changing Window Title
To change window title use `pWindowSetTitle()` function:
```
void pWindowSetTitle(const char* pTitle);
```
- `const char* pTitle` (default: `{,}`, max: `256`).

### Changing Window Background Color
To change window background color use `pWindowSetBackground()` function:
```
void pWindowSetBackground(unsigned int pRed, unsigned int pGreen, unsigned int pBlue);
```
- `unsigned int pRed` (default: `0`),
  - value `> 255` changes to `255`,
- `unsigned int pGreen` (default: `0`),
  - value `> 255` changes to `255`,
- `unsigned int pBlue` (default: `0`),
  - value `> 255` changes to `255`.