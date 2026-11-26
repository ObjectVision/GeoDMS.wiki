_[[User Guide GeoDMS GUI]]_ - desktop components

## starting the application

The GeoDMS GUI starts with an *empty* project: no configuration is loaded until you open one.

You can open a configuration in the following ways:

* File > Open Configuration (Ctrl-O): select a configuration file.
* File > _Recent configurations_: pick one of the configurations you opened before.
* File > Reopen last Configuration (Alt-R): opens the configuration that was open last, i.e. the first entry of the _Recent configurations_ list. When a configuration is already loaded, the same menu option and shortcut reload *that* configuration (see [[Main menu]]).
* From a shortcut or the command line: pass the configuration file as argument, e.g. `GeoDmsGuiQt.exe C:/prj/myproject/cfg/main.dms`. This is the recommended way to open a project that you use often. Optionally, add the full name of a tree item to activate after loading.
* Automatically at start-up: activate _Reopen last configuration at startup_ in the [[GUI Options dialog]], section Startup. The GeoDMS then loads the configuration of the previous session again, without asking.

The splash screen only appears when the GeoDMS starts empty. A configuration can also be loaded at start-up, from the command line or through the option above. In that case the main window appears right away, and the configuration is read behind it. So any error message about the configuration appears on top of a window that is already there.

## desktop
After you start the application, the following window appears:


![](images/GUI/desktop.png)
This main window has the following components:


## titlebar
![](images/GUI/titlebar.png)

The titlebar shows the opened configuration and the GeoDMS version information.

## main menu 
![](images/GUI/mainmenu.png)

The menu bar shows the main menu options. For a description of all menu options, see the section [[menu options|Main menu]].

## addressbar
![](images/GUI/addressbar.png)

The address bar shows the active item. You can copy the full name of an item to or from this address bar.

Use the buttons with the left and right arrows, on the right, to go to the next or previous item. The button with the down arrow, on the left, shows a list of all visited tree items. 

## toolbar
![](images/GUI/toolbar.png)

The toolbar has the tools for the type of view (see [[Map View]] or [[Table View]] for a description) and the tools to activate a detailpage.  

## treeview
![](images/GUI/treeview.png)

The treeview, with the first level items expanded and the active item marked. See the section [[TreeView]] for more information. 

## detailpage
![](images/GUI/detailpage.png)

The Detail Pages are a set of tabs that show information on the selected Treeview item. The section [[Detail pages]] describes these pages. 

## eventlog
![](images/GUI/eventlog.png)

The Eventlog shows progress information on reading, calculating or writing data. It also shows warnings and errors. The [[Eventlog]] section has more information.

## statusbar
![](images/GUI/statusbar.png)

The statusbar shows the number of items still to be calculated and the memory usage. If a map view is open, it also shows the coordinates in the map (X, Y and ZoomLevel).

## Fixed versus toggleable components

The titlebar, main menu and statusbar are always visible. You can hide the other components (and show them again) from the menu option > View, or with an Alt _number_ keyboard combination.      

