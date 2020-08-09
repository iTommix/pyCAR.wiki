With the new Codebase of pyCAR you can develope your own modules to extend pyCAR.

This Wiki explains how to do it, and what is necessary. There is also a Example module in the modulesfolder. 

### 1. The Module-Folder

There **must** be 3 files in the module folder:

* **button.png** is the button on the mainscreen. Use PNG sized 80x80 pixels
* **gui.ui** is the Qt-Gui for your module. Explanations below
* **module.py** is your python module in Python3

If you want a background image for your module, add a file named skin.png sized 700x480 pixels.

### 2. The Gui

The Gui can be created with Qt-Designer. You can download the Designer from [here](https://build-system.fman.io/qt-designer-download)

The Gui contains pages as QWidget-Elements sizes 700x480 pixels. Each module must have at least one Page. If you planned a module with several stages (like the mp3-module), add a page for each stage. Name the pages as page1, page2, page3 and so on.

The first page (page1) will be called when the button for your module on the mainscreen is pressed.

### 3. module.py

Your Code for the module to work looks like this:



    from PyQt5 import QtWidgets, QtGui
    class example(QtWidgets.QMainWindow):
    
    	def __init__(self, parent=None, settings=None):
    		QtWidgets.QWidget.__init__(self, parent)
    
    	def loaded(self):
        ...

    	def ready(self):
        ...

    	def focus(self):
        ...
    
    	def play(self):
        ...
    
    	def stop(self):
        ...

    	def unload(self):
        ...
 


What happens on module loading?

1. The configuration for your module will be read ([see below](https://github.com/iTommix/pyCAR/wiki/Module-creation#6-module-configuration))
2. An instance of your module will be created
3. Your GUI will be assigned to your module. If you have more than one pages, a back button will be assigned to the pages, too.
4. If you have a Skin, this will be also assigned to your module
5. The settings for your module and pyCAR itself will be assigned to your module

Your settings are accessible as a dict with

`self.settings`

while methods of pyCAR are accessible with

`self.parent`

If you have more than one page you can access them with

`self.parent.setPage(self.stack, pagenumber)`

You **must** have at least one method in your module. It's mandatory:

`def loaded(self):`

This method will be called if your module is completeley loaded and ready. You should not access any objects from your Gui in the `__init__` method, because at this point your Gui isn't populated.

There are useful methods that are called by the main program if implemented in your module:

`def ready(self):`

This is called when the system has loaded all modules. For example, if you need values ​​from settings of the setup module, you should only access them here, as your module may have been loaded earlier as a setup module.

`def focus(self):`

This will be called if you press your button on the mainscreen to tell your module it got the focus now.

`def play(self):`

Suppose your module offers to play music and you want it to start right after after you press the button in the mainscreen, add this method and start the player from here. The volume for each module playing music is unique. When you toggle the volume, the volume will be set for the module playing (not globally). For this reason, your configuration is to define the desired volume itself  ([see below](https://github.com/iTommix/pyCAR/wiki/Module-creation/_edit#6-module-configuration)).

`def stop(self):`

In case you add the **play** method because you play some music or the like, you should add this method as well. This will be called if another module is selected and also got a play method. In this case your player should stop playing here.

`def unload(self):`

This will be called if you quit pyCAR.

### 4. Access methods from pyCAR

`self.parent.setInfo(artist, title)`

This method will display the artist and title of the piece playing in the mainscreen

`self.parent.stopPlayer()`

This will force any other module to stop playing music. If your module itself is a music player, you dont need to call this in the `focus()` or `play()` methods, because pyCAR do it for you. A module that using this is the phone if a call comes in.

`self.parent.resume()`

In case your module prompts any other module to stop the music, you can call this to resume.

There are also methods related to a connected cellphone to call:

`self.parent.mobile.getConnectedDevice()`

Returns the MAC-Address of the phone or False if there is none.

For other methods refer the module mobile.py located in the system folder.

### 5. Gui Tweaking

Texts desired for labels in your Gui may exceed the space available in the given labels, making the letters look awkward. When you choose QTLabel rather than QLabel, text will be cut on the right and three points will be added:

`This is a very long text to display and it won ...`

In order to use QTLabel, open you gui.ui file in a texteditor, and at the end prior to the tag <resources/> add:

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
  <pulseaudio>{"balance": 0, "fader": 0, "card": 0, "profile": "Stereo-Ausgabe + Stereo-Eingabe", "port": "Headphones", "alsa": "Headphone"}</pulseaudio>
</pyCAR>
```
Inside the `<modules>` Tags insert the configuration for your module. As an example look at the so named module:

`<module description="An example how to make modules for pyCAR" name="example" label="Example" enabled="1" order="7" pages="2">{}</module>`

* name    : The name and folder of your module
* label   : The title on the mainscreen under your icon
* enabled : Should the module be loaded or not
* order   : The order of the module on the mainscreen
* pages   : How many pages are in your Gui
* description : What your module do ;)

Between your `<module>` Tags define the configuration for your module. This will be assigned on load to your module as a dict `self.settings`. The configuration is in json notation `{}`, for example:

`{"volume": {"property": "application.name", "identyfier": "MPlayer", "value": 20}, "lastPage": 1}`

### About Volume:

Pulseaudio handles inputs as "sink inputs" which in turn are streams. In order to change the volume of your player/stream, the stream in question needs to be addressed. There are many ways to identify a stream, yet your configuration will need the parameters. Let us have a look into how the mp3-module handles it:

While your player is playing run this `pactl list sink-inputs` on the commandline. In case of the mp3-module which uses MPlayer it looks like

`Ziel-Eingabe #1

	Treiber: protocol-native.c
	Besitzer-Modul: 3
	Client: 3
	Ziel: 1
	Abtastwert-Angabe: s16le 2ch 44100Hz
	Kanalzuordnung: front-left,front-right
	Format: pcm, format.sample_format = "\"s16le\""  format.rate = "44100"  format.channels = "2"  format.channel_map = "\"front-left,front-right\""
	Unterbrochen: nein
	Stumm: nein
	Lautstärke: front-left: 13107 /  20% / -41,94 dB,   front-right: 13107 /  20% / -41,94 dB
	        Verteilung 0,00
	Pufferlatenz: 402811 usec
	Ziel-Latenz: 103110 usec
	Resample-Methode: copy
	Eigenschaften:
		media.name = "15 We Are What We Are [Mix Cut] (Original Mix).mp3"
		application.name = "MPlayer"
		native-protocol.peer = "UNIX socket client"
		native-protocol.version = "32"
		application.process.id = "748"
		application.process.user = "pi"
		application.process.host = "pyCAR"
		application.process.binary = "mplayer"
		application.language = "C"
		window.x11.display = ":0"
		application.process.machine_id = "e99d0b5544b347d4994934214cbc2113"
		application.process.session_id = "c1"
		module-stream-restore.id = "sink-input-by-application-name:MPlayer"`

As you will easily see, the mp3-module is identified by **application.name** through the value **MPlayer**. So, in your configuration the following should be set for volume:

* property   : application.name
* identyfier : MPlayer
* value : The value of volume

(Thought: A better idea is to use **application.process.id** if your module isn't the only one who use an mplayer?)

All settings from your module will be stored in the config.xml if you exit pyCAR (on reboot or quit).