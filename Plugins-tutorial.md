This page gives very brief introduction to plugin interface. See [documentation for developers](http://hlamer.github.com/mksv3/devindex.html) for full information.

## Hello world plugin
To create "Hello, world" plugin, go to mksv3 sources directory, and create file **mks/plugins/helloworld.py** with the next code:
```python
from PyQt4.QtGui import QMessageBox

from mks.core.core import core

class Plugin:
    def __init__(self):
        core.messageToolBar().appendMessage("Hello, world!")
    
    def del_(self):
        QMessageBox.information(None, "Hello, world", "Hello world plugin is shutting down")
```


## Plugin interface
Plugin consists of next elements:

*    Class **Plugin**. mksv3 core searches for such class in the Python module or package and creates an instance.
*     Method **Plugin.__init__** shall initialize themselves in this method. Remember that initialization **must** be quick. See [Startup performance](Startup performance).
*    Method **Plugin.del_** shall terminate the plugin. Termination includes removing actions, which had been added to the main menu, removing dock widgets, disconnecting from signals, etc.

Plugin may be either **module or package**. Create packages, if your plugin contains more than one file. In this case Plugin class shall be defined in the \__init__.py.

## How do I..
This section contains few examples of core usage. It is intended to give basic idea about plugins creation. Remember, that full documentation is [here](http://hlamer.github.com/mksv3/devindex.html).

### Add my action to the main menu
### Add dock widget
### Show message on the status bar
### Get notified, when new file had been opened