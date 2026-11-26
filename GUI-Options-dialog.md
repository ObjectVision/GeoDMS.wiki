_[[User Guide GeoDMS GUI]]_ - GUI Options dialog

## dialog

You open the GUI Options dialog from the Settings main menu option.

![](images/GUI/gui_options.png)

You can set the following options.

TreeView:

* _Follow OS layout_: by default the TreeView shows tiny light grey lines, which help the user to relate subitems to their parent items. In some configurations drawing these lines can cause problems. In that case, enable this option, and the TreeView uses the default style of the operating system. The way the active item is marked follows the desktop theme (accent colour and dark mode), whether this option is on or off; see [[TreeView]], section _colours_.
* Show hidden items: [[Tree Items|Tree item]] can be configured to be hidden in the tree, with the [[property]] _isHidden = "True"_. This option shows or hides such items in the [[TreeView]]. The same switch is also known as *admin mode*:
   - You can set it for a single session with the `/SA` or `/CA` [[command line option|Command-line-options]]. That is the way to start one project with hidden items visible, without changing the setting for every other project.
   - A configuration can also carry its own value, as `ConfigSettings/Overridable/ShowHiddenItems` (see [[Config Options dialog]]). That value is applied every time the configuration is opened, on top of whatever is ticked here.
   - Note that pressing OK in this dialog writes all of its checkboxes to the registry, including a value that came from the command line.
* Show state colors: with this option on, the TreeView uses colors to show the status of a tree item. You can select the color of each of the five states: idle, scheduled (pending), data ready, standby and failed; see [[TreeView]], section _colours_.

Map View:

* Background color: sets the background color of the [[Map View]] (white by default).
* Default classification ramp colors: default classifications in the Map View use a color ramp. Here you set its start and end color.
* Minimum pixel size for drawing polygons: on a large scale, small polygons can become invisible. With this setting, polygons that would be drawn smaller than the configured pixel size at a certain scale are not drawn. A larger size makes drawing a polygon layer faster. The PenWidth/PenWorldWidth settings are not taken into account when deciding whether to draw a polygon.

Table/Statistics View:

* Show thousand separator: shows a thousand separator in numbers, to make (large) numbers easier to read.

Startup:

* Reopen last configuration at startup: if this option is on, the GeoDMS GUI loads the configuration of the previous session again when it is started without a configuration on the command line. By default this option is off. The GeoDMS then starts with an empty project, and you open a configuration in one of these ways:
   - with File > Open Configuration;
   - from the list of recent configurations;
   - with File > Reopen last Configuration (Alt-R).

  See [[Desktop components]], section starting the application.
