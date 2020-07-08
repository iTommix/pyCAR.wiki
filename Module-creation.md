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

1. The configuration for your module will be read ([see below](https://github.com/iTommix/pyCAR/wiki/Module-creation#6-module-configuration))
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

You **must** have at least one method in your module. It's mandatory:

`def loaded(self):`

This method will be called if your module is completeley loaded and ready. You should not access any objects from your Gui in the `__init__` method, because at this point your Gui isn't populated.

The other methods are usefull, depending of what your module does:

`def focus(self):`

This will be called if you press your button on the mainscreen to tell your module it got the focus now.

`def play(self):`

If your module offer some music to play or similar and it should be started immediately after your button on the mainscreen is pressed, add this method and start here your player. Because the volume for every module which is playing music is unique. That means if you press volume up or down, it set the volume for the module actually playing (not global). In this case your configuration should have its own volume defined ([see below](https://github.com/iTommix/pyCAR/wiki/Module-creation/_edit#6-module-configuration)).

`def stop(self):`

In case you add the **play** method because you play some music or similar, you should add this method as well. This will be called if another module is selected and also got a play method. In this case your player should stop playing here.

### 4. Access methods from pyCAR

`self.parent.setInfo(artist, title)`

This mirror the Artist and Title of the music is playing to the mainscreen.

`self.parent.stopPlayer()`

This force another module to stop playing music. If your module itself is a music player, you dont need to call this in the `focus()` or `play()` methods, because pyCAR do it for you. A module that using this is the phone if a call comes in.

`self.parent.resume()`

If your module forced an other one to stop the music, you can call this to resume play.



There are also methods related to a connected cellphone to call:

`self.parent.mobile.getConnectedDevice()`

Returns the MAC-Address of the phone or False if there isn't one

For other methods refer the module bluez.py located in the system folder.

### 5. Gui Tweaking

If you have labels in your Gui, sometimes the text in it is bigger than the label itself. In this case your text looks not pretty. You can use `QTLabel` instead of `QLabel` in you Gui. Your text will be cutted on the right and three points will be added:

`This is a very long text to display and it won ...`

To use this open you gui.ui file in a texteditor, and at the end before `<resources/>` add this:

```
<customwidgets>
  <customwidget>
    <class>QTLabel</class>
    <extends>QLabel</extends>
    <header>QTWidgets</header>
  </customwidget>
</customwidgets>
```

Then you can replace every `<widget class="QLabel"` with `<widget class="QTLabel"`

### 6. Module configuration

To make your module working, you have to add it to config.xml located in the system folder.

```
<?xml version="1.0" encoding="UTF-8" ?>
<pyCAR>
  <modules>
       ...
  </modules>
  <volume>{"mute":0,"balance":0,"volume":30}</volume>
</pyCAR>
```
Inside the `<modules>` Tags insert the configuration for your module. As an example look at the so named module:

`<module name="example" label="Example" enabled="1" order="7" pages="2">{}</module>`

* name    : The name and folder of your module
* label   : The title on the mainscreen under your icon
* enabled : Should the module be loaded or not
* order   : The order of the module on the mainscreen
* pages   : How many pages are in your Gui

Between your `<module>` Tags define the configuration for your module. This will be assigned on load to your module as a dict `self.settings`. The configuration is in json notation `{}`, for example:

`{"volume": 36, "lastPage": 1}`

All settings from your module will be stored in the config.xml if you exit pyCAR (on reboot or quit).