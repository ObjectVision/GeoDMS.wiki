_[[User Guide GeoDMS GUI]]_ - eventlog

## eventlog

![](images/GUI/eventlog_with_messages.png)

The eventlog component shows messages on the progress of the calculation process. It also shows the warnings and errors that might occur during the process.
Colors indicate the contents or the severity type of each message.

## tools

At the right side of the eventlog, 4 tools are available:

|tool|description|
|----|-----|
| ![](images/GUI/tools/TB_copy.bmp)| copy the selected eventlog messages to the clipboard.|
| ![](images/GUI/tools/EL_selection.bmp)| turn eventlog filter on/off, see next paragraph |
| ![](images/GUI/tools/EL_clear.bmp)| clear all eventlog messages.|
| ![](images/GUI/tools/EL_scroll_down.bmp)| scroll the messages to the bottom and keep up with the new log messages.|

## filter
![](images/GUI/eventlog_with_options.png)

The eventlog filter selects the relevant messages in the eventlog. Use the check boxes to select the relevant message categories. The eventlog filter also works as a legend: it shows which text color is used for which category.

The left side groups the check boxes per subject:
* _Calculation Progress_: _minor_ and _major_ progress messages.
* _Storage_: messages on reading from (_read_) and writing to (_write_) a storage.
* _Background Layer_: messages on the _connection_ to a background layer server and on the individual tile _request_s.
* The row below these three blocks selects on severity, not on subject: _Case mix-up warnings_, _other warnings_ and _error_. Case mix-up warnings are warnings on deprecated mix-ups of upper and lower case in item and function names. You can also switch them for a single run with the `/SW` (show) or `/CW` (hide) [[command line option|Command-line-options]].
* The column to the right of the blocks selects the remaining message categories: _commands_, _memory_ and _other_.

One kind of message never appears here: the report that GeoDMS writes when it ends on a *fatal* error. GeoDMS writes that report straight to the session log file and to standard error. It bypasses the eventlog on purpose, because the eventlog goes down with the rest of the application.

So when the GUI disappears without an error message, the explanation is in the session log. You start the session log with the `/L` [[command line option|Command-line-options]]. See *the log file and fatal errors* on that page.

The _Filter on text part_ of the eventlog filters messages on parts of their text (case insensitive). The Filter button becomes active when you type a (new) text into the textbox. The button then applies the filter in the text box. The Clear button clears the contents of the textbox (if the box contains characters).

The _Filter message contents_ block has additional filter settings, in two subblocks:
* Clear eventlog before: this option clears the whole eventlog when a new configuration is opened (open configuration), when the current configuration is reopened (reopen configuration), or both.
* Add to each message: this option filters the contents of each message. You can add or remove the date/time, the thread number and the message category of each message.
     

