_[[User Guide GeoDMS GUI]]_ - Config Options dialog

## dialog

You open the Config Options dialog from the Settings main menu option.

![](images/GUI/config_options.png)

The contents of this dialog depend on the opened configuration. The dialog shows all string [[parameters|parameter]] configured in the container _ConfigSettings_ > _Overridable_. With this dialog you can overrule each parameter with a value for the local machine. That value is stored in the Windows Registry of the local machine. Tick _Session_ to keep the override for the current session only; the next time the project is opened, the configuration's own value returns.

In this way you can set the generic configured folders to the folders as they are on your computer.

## settings the GeoDMS itself recognises

Most entries under _ConfigSettings_ > _Overridable_ are read by the configuration itself, through the [[placeholder|Folders and Placeholders]] mechanism. A few names are read by the GeoDMS:

| Name | Effect |
|---|---|
| `ShowHiddenItems` | `'True'` or `'False'`: whether items configured with `IsHidden = "True"` are shown in the [[TreeView]] when this configuration is opened. Lets a project, such as a demo or a delivered model, keep its scaffolding out of sight on whatever machine it is opened, instead of depending on the setting that the user happens to have. |

Such a setting is applied to the session; it is not written to the registry. This means:

- the user's own preference in the [[GUI Options dialog]] stays as it was;
- the checkbox there still works for the rest of the session;
- reopening the configuration applies its value again.

A `/SA` or `/CA` on the [[command line|Command-line-options]] is an explicit choice for that one session, and it wins over the configuration.

A value that is neither true nor false is ignored, with a warning in the [[Eventlog]]. The same holds for a value that cannot be calculated at all. The setting only decides whether a tree item is visible, and that is never a reason to refuse to open the configuration.

For background on the Multi Tasking (MT1/MT2) options, see [[Multi Tasking|Multi-Tasking]].

