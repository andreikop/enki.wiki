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

    def moduleConfiguratorClass(self):
        return None
```


## Plugin interface
Plugin consists of next elements:

* Class **Plugin**. mksv3 core searches for such class in the Python module or package and creates an instance.
* Method **Plugin.__init__** shall initialize themselves in this method. Remember that initialization **must** be quick.
* Method **Plugin.del_** shall terminate the plugin. Termination includes removing actions, which had been added to the main menu, removing dock widgets, disconnecting from signals, etc.
* Method **moduleConfiguratorClass**. Shall return None, or [module configurator](http://hlamer.github.com/mksv3/core/uisettings.html#mks.core.uisettings.ModuleConfigurator)

Plugin may be either **module or package**. Create packages, if your plugin contains more than one file. In this case Plugin class shall be defined in the \__init__.py.

## How do I..
This section contains few examples of core usage. It is intended to give basic idea about plugins creation. Remember, that full documentation is [here](http://hlamer.github.com/mksv3/devindex.html).

### Add my action to the main menu
```python
action = core.actionManager().addAction( "mHelp/aAboutQt", self.tr('About &Qt...'), QIcon(':mksicons/qt.png'))
```

### Add dock widget to the main window
```python
from mks.fresh.dockwidget.pDockWidget import pDockWidget
class MitSchemeDock(pDockWidget):
...

self._dock = MitSchemeDock(self._mitScheme.widget())
core.mainWindow().addDockWidget(Qt.BottomDockWidgetArea, self._dock)
```

### Read and write settings of my plugin
```python
filters = core.config()["FileBrowser"]["NegativeFilter"]  # read
core.config()["FileBrowser"]["NegativeFilter"] = filters # write
```

### Get notified, when new file had been opened
```python
core.workspace().documentOpened.connect(self.applyLanguageToDocument)
```

### Add my own settings to the settings dialog
```python
from mks.core.uisettings import ModuleConfigurator, ChoiseOption, TextOption
class Configurator(ModuleConfigurator):
    def __init__(self, dialog):
        ModuleConfigurator.__init__(self, dialog)
        
        from mitscheme import MitSchemeSettings
        widget = MitSchemeSettings(dialog)
        dialog.appendPage(u"Modes/MIT Scheme", widget, QIcon(':/mksicons/languages/scheme.png'))

        # Options
        self._options = [ ChoiseOption(dialog, core.config(), "Modes/Scheme/Enabled",
                                       {widget.rbWhenOpened: "whenOpened",
                                        widget.rbNever: "never",
                                        widget.rbAlways: "always"}),
                          TextOption(dialog, core.config(), "Modes/Scheme/InterpreterPath", widget.leInterpreterPath)
                        ]

class Plugin(QObject):
    def moduleConfiguratorClass(self):
        return Configurator
```