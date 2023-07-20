This page describes how to embed TuiView in another PyQt5 application.

# Creating TuiView windows #

The recommended way to create TuiView windows in your own application is to use the [GeolinkedWindows](https://tuiview.readthedocs.io/en/latest/tuiview_geolinkedviewers.html#tuiview.geolinkedviewers.GeolinkedViewers) interface:

```python
import sys
from PyQt4 import QtGui
from tuiview import geolinkedviewers

app = QtGui.QApplication(sys.argv)

glviewers = geolinkedviewers.GeolinkedViewers()
viewer = glviewers.newViewer()

app.exec_()
```
viewer will be an instance of [ViewerWindow](https://tuiview.readthedocs.io/en/latest/tuiview_viewerwindow.html#tuiview.viewerwindow.ViewerWindow). **Note:** you can pass a filename to the glviewers.newViewer() function to start with an open file, otherwise call addRasterInternal()/addVectorInternal() on the ViewerWindow instance to add files programmatically.

# Creating Tuiview widgets #

You can also add the [TuiView widget](https://tuiview.readthedocs.io/en/latest/tuiview_viewerwidget.html#tuiview.viewerwidget.ViewerWidget) (the part of the window that holds the map) to your own windows and widgets:

```python

import sys
from PyQt4 import QtGui
from tuiview import viewerwidget

app = QtGui.QApplication(sys.argv)
w = QtGui.QWidget()
layout = QtGui.QVBoxLayout()
map = viewerwidget.ViewerWidget(w)
layout.addWidget(map)
w.setLayout(layout)
w.resize(250, 150)
w.move(300, 300)
w.setWindowTitle('Simple')
w.show()

app.exec_()

```
