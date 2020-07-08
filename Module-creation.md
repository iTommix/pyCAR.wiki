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



    from PyQt4 import QtGui
    class example(QtGui.QMainWindow):
    
    	def __init__(self, parent=None, settings=None):
    		QtGui.QWidget.__init__(self, parent)
    
    	def loaded(self):
        ...
    
    	def focus(self):
        ...
    
    	def play(self):
        ...
    
    	def stop(self):
        ...
        
    def main():
        app = QtGui.QApplication(sys.argv)
        form = example()
        form.show()
        sys.exit(app.exec_())
        
    if __name__ == "__main__":
        main()


What happen on module loading?

1. The configuration for your module will be read (see below)
2. An instance of your module will be created
3. Your GUI will be assigned to your module
4. If you have a Skin, this will be also assigned to your module
5. The settings for your module and pyCAR itself will be assigned to your module

Your settings are accessible as a dict with

`self.settings`

while methods of pyCAR are accessible with

`self.parent`

If you have more than one page you can access them with

`self.stack.setCurrentIndex(pagenumber)`

