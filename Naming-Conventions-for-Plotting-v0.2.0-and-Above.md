# Introduction
The naming conventions below are used for plotting to indicate behaviors, specify objects, and define functionality.

## Axis, Axes, Axeses
The Matplotlib convention for using _axis_ and _axes_ is followed.  That is, _axis_ is the thing that gets ticks and tick labels, e.g. the x-axis or the y-axis.  The _axes_ is a two or more _axis_ that creates a plot area.

In addition, we use the grammatically incorrect term _axeses_ to denote multiple _axes_.  For example:
```python
axeses = plt.subplots(2, 2)
```

## General Definitions
Below are some general definitions that are used in the library.

### Plot and Figure
The nomenclature used follows that of Python, which uses _plot_ differently than how it might be used colloquially.  That is, what Matplotlib calls a _Figure_ might be called a _plot_ in more general usage.
* Plot/plotting - Used to indicate the creation of lines, bars, patches, and other graphics/display of the data.  For example, plot a line.
* Figure - Used to indicate a Matplotlib figure.

### Format
Establishes the font size, line widths, marker sizes, and colors.  In the library, this means calling
```python
PlotHelper.Format()
```
which does this work.

### Finalize
To _finalize_ a figure is to call
```python
plt.show()
```
and to make further plotting operations impossible.  Note that the figure can still be saved as an image.

## Plot Functions Nomenclature
The plotting functions have been broken down into useful types.  Some types create complete figures, other types do smaller, more generalized, work.

### New___Figure
Creates a new figure and does initial formatting.

#### Do
* Create a new figure and axis (or axes).
* Specialized formatting of the plot (things outside the scope of the _*mpstyle files and `PlotHelper.Format()`).

#### Don't
* Call `PlotHelper.Format()` (this should be done before calling `New___Figure`).
* Plot lines, curves, patches, et cetera.
* Finalize the plot (don't call `plt.show()`).

### FormatNew___Figure
Combines `Format` and `New__Figure` from above.  This means calling `PlotHelper.Format()`, creating a new figure, and doing additional initial formatting.

This syntax/functionality is included because there are a few use cases that require it.  However, it is strongly recommended to avoid it when possible.  If used, the user should be aware that it may break 3rd party libraries that do not expect this behavior.

#### Do
* Call `PlotHelper.Format()`.
* Create a new figure and axis (or axes).
* Specialized formatting of the plot (things outside the scope of the _*mpstyle files and `PlotHelper.Format()`).

#### Don't
* Call `PlotHelper.Format()` (this should be done before calling `New___Figure`).
* Plot lines, curves, patches, et cetera.
* Finalize the plot (don't call `plt.show()`).

#### Return
* Figure and axis/axes.

#### Example
```python
def NewFigure():
    figure  = plt.figure()
    axes    = figure.gca()
    return figure, axes
```

### Plot____
This is where the data is graphically created.  Its use cases would be to standardize appearances and do additional calculations, amongst other things.

#### Do
* Plot lines, patches, et cetera.
* Formatting of lines, et cetera.
* Labeling of lines (for the legend).

#### Don't
* Do other formatting of the plot.
* Label the title, x-axis, or y-axis.
* Finalize the plot (don't call `plt.show()`).

#### Example
```python
def PlotCurves(axes, x, y, yPredicted):
    axes.plot(x, y, label="Actual")
    axes.plot(x, yPredicted, marker="o", label="Predicted")
```

### New___Plot
This combines `New__Figure` and `Plot__` from above.

#### Do
* Create a new figure and axis (or axes).
* Plot lines, patches, et cetera.
* Format the lines, et cetera.
* Label the lines (for the legend).

#### Don't
* Call `PlotHelper.Format()` (this should be done before calling `New___Plot`).
* Finalize a plot (don't call `plt.show()`).
* Create the legend.

#### Return
* Figure and axes/axeses.

#### Example
```python
def NewCurvesPlot(x, y, yPredicted):
    figure, axes = NewFigure()
    PlotCurves(axes, x, y, yPredicted)
    return figure, axes
```

### Create___
This is an entire figure from start to finish.

#### Do
* Format the plot (call `PlotHelper.Format()`).
* Create a new figure and axes (or axeses).
* All plotting of lines, patches, et cetera.
* Label the title, x-axis, and y-axis.
* Additional formatting such as displaying grid lines, et cetera.
* Create the legend (if required).
* Finalize the plot (call `plt.show()`).

#### Don't
* Write images or other output that saves the plot.

#### Return
* Figure.

#### Example
```python
def CreateSomePlot(cls, data, xColumnName, hueColumnName):
    PlotHelper.Format()
    axis   = sns.countplot(x=xColumnName, data=data, hue=hueColumnName)
    figure = plt.gcf()
    plt.legend(loc="upper right")
    PlotHelper.Label(axis, title="Title", xLabel="x", yLabel="Y")
    plt.show()
    return figure
```