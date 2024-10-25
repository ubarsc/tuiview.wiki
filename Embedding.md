This page describes how to embed TuiView in another PyQt5/PySide6 application.

# Creating TuiView windows #

The recommended way to create TuiView windows in your own application is to use the [GeolinkedWindows](https://tuiview.readthedocs.io/en/latest/tuiview_geolinkedviewers.html#tuiview.geolinkedviewers.GeolinkedViewers) interface:

```python
import sys

# Import correct module for your TuiView version (use only one of the lines below!)
# PyQt5/TuiView <= 1.2.*
from PyQt5.QtWidgets import QApplication
# PySide6/TuiView >= 1.3.*
from PySide6.QtWidgets import QApplication

from tuiview import geolinkedviewers

app = QApplication(sys.argv)

glviewers = geolinkedviewers.GeolinkedViewers()
viewer = glviewers.newViewer()

app.exec()
```
viewer will be an instance of [ViewerWindow](https://tuiview.readthedocs.io/en/latest/tuiview_viewerwindow.html#tuiview.viewerwindow.ViewerWindow). **Note:** you can pass a filename to the glviewers.newViewer() function to start with an open file, otherwise call addRasterInternal()/addVectorInternal() on the ViewerWindow instance to add files programmatically.

# Creating Tuiview widgets #

You can also add the [TuiView widget](https://tuiview.readthedocs.io/en/latest/tuiview_viewerwidget.html#tuiview.viewerwidget.ViewerWidget) (the part of the window that holds the map) to your own windows and widgets:

```python

import sys

# Import correct module for your TuiView version (use only one of the lines below!)
# PyQt5/TuiView <= 1.2.*
from PyQt5.QtWidgets import QApplication, QWidget, QVBoxLayout
# PySide6/TuiView >= 1.3.*
from PySide6.QtWidgets import QApplication, QWidget, QVBoxLayout

from tuiview import viewerwidget

app = QApplication(sys.argv)
w = QWidget()
layout = QVBoxLayout()
map = viewerwidget.ViewerWidget(w)
layout.addWidget(map)
w.setLayout(layout)
w.resize(250, 150)
w.move(300, 300)
w.setWindowTitle('Simple')
w.show()

app.exec()

```
