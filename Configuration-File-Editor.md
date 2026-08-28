GeoDMS [[configuration files|configuration file]] can be viewed or edited with an [ASCII editor](https://en.wikipedia.org/wiki/Text_editor). We advise using an editor supporting parameters for opening a file and positioning a cursor. This makes editing easy; the menu option: edit configuration source in the [[GeoDMS GUI]] can immediately show the relevant part of the code (if the setting in the Tools > Options is correctly configured).

We have experience and made language definition files available (highlighting the GeoDMS grammar in different colours) for two editors.

As the development of Crimson Editor has stopped, we advise using Notepad++.

## Visual Studio Code or Visual Studio 22/26
For intensive users, we recommend using Visual Studio Code (https://code.visualstudio.com/download). You can also download a language server file from [GeoDMS_Languages/releases/latest](https://github.com/ObjectVision/GeoDMS_Languages/releases/latest), and install it via the extension window (ctrl+shift+x). 

In the GeoDMS GUI, configure the Local Machine Option to enable jumping to the editor. By setting up the application field to:

```
"C:\Users\[username]\AppData\Local\Programs\Microsoft VS Code\Code.exe"
```

And the parameters field:
```
--goto "%F":%L
```

## Notepad ++

We recommend using the text editor [Notepad++](https://notepad-plus-plus.org/downloads). A language file for each software release is available in the same folder as the installed GeoDMS software (%programfiles%/ObjectVision/GeoDmsVersion).  

For instructions on how to import the language file into Notepad++ see [[Setup GeoDMS language file in Notepad|Setup-GeoDMS-language-file-in-Notepad]]. Take the one that ships with your GeoDMS version: **since 20.19.0** it spells operators and [[value types|value type]] the way the engine registers them, so a config written with its completions raises no [[case mix-up warnings|Tree-item-name]].

To make sure GeoDMS understands where Notepad++ is installed, select your application with the folder button next to the application. 
The application control shows the path of the editor, e.g.: 

```
"C:/Program Files/Notepad++/Notepad++.exe"
```

Parameters can be set to open the correct file and position in the file. With the button: Set default parameters for editor, the advised settings are set: 

```
"%F" -n%L
```

If you installed Notepad ++ in a different folder than Notepad suggested, adjust the reference to the folder.

## Crimson Editor

For Crimson Editor (if you still want to use it, use [version 3.70](http://www.crimsoneditor.com)), language definition files can be
downloaded here: [CE_syntax_files](https://geodms.nl/downloads/CE/CE_syntax_files.zip)

Copy the contents of the zip file in the indicated folders in the Crimson Editor program files folder.

In the [[GeoDMS GUI]] the setting for Settings > local machine options > application should be:

```
"%ProgramFiles32%\Crimson Editor\cedt.exe"
```

with as command line parameters: 
```
/L:%L "%F"
```

If you installed Crimson Editor in a different folder than the folder Crimson Editor suggested, adjust the reference to the folder. If your folder contains spaces, please use the quoted full path as in the NotePad++ example.