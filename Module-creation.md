With the new Codebase of pyCAR you can develope own modules to extend pyCAR.

This Wiki explains how to do it, and what is necessary. There is also a Example module in the modulesfolder. 

### 1. The Module-Folder

There **must** be 3 files in the module folder:

* **button.png** is the button on the mainscreen as an PNG and size 80x80 pixels
* **gui.ui** is the Qt-Gui for your module. Explainations below
* **module.py** is your python module in Python3

If you want a background image for your module, add a file named **skin.png** with the size of 700x480 pixels.

### 2. The Gui

The Gui can be created with Qt-Designer. You can download the Designer from [here](https://build-system.fman.io/qt-designer-download)

The Gui contains pages as QWidget-Elements with the size of 700x480 pixels. Each module must have at least 1 Page. If you planned a module with several stages (like the mp3-module), add a page for each stage. Name the pages as page1, page2, page3 and so on.

The first page (page1) will be called when the button for your module on the mainscreen is pressed.

### 3. module.py

Your Code for the module to work looks like this:

