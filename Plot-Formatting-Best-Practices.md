# Introduction
The library adopts the practice of _Separation of Interests_ in regard to formatting plots.  Conceptually, this means the formatting is removed from the creation of plots.  This simplifies the creation of plots by requiring less code writing, declutters the plot functions by removing code from them, and allows the formatting to be changed as necessary without creating new plot functions.

Conceptually, this means removing all the formatting commands from the plot functions.  As a matter of practicality, this is not possible.  It would be too restrictive in its use.  Therefore, while the majority of the formatting is done upfront, in-function formatting methods are provided.

This page describes how to utilize all the formatting mechanisms to achieve the best results.

# SetSettings, PushSettings, and PopSettings
To establish or temporarily change the format settings, the functions below are used.
```python
PlotHelper.SetSettings(...)
PlotHelper.PushSettings(...)
PlotHelper.PopSettings()
```

These functions do not actually change the formatting; that is done with _Format_.  These functions just store the formatting information for later use.

## SetSettings
_SetSettings_ is used to establish the default settings.  It is best used at the very beginning of your project.  Settings supplied here will overwrite the internal, built-in settings and become the new defaults.

## PushSettings and PopSettings
_PushSettings_ is used to temporarily overwrite the format settings.  The original settings can be restored with _PopSettings_.  _Push_ and _Pop_ should always be called in pairs.  However, _PushSettings_ uses an _autopop_ technique.  If _Push_ is called again before calling _Pop_, _Push_ will automatically call _Pop_.  Therefore,
```python
PlotHelper.PushSettings(...)
PlotHelper.PopSettings()
PlotHelper.PushSettings(...)
PlotHelper.PopSettings()
```
and
```python
PlotHelper.PushSettings(...)
PlotHelper.PushSettings(...)
PlotHelper.PopSettings()
```
are equivalent.

_Push_ and _Pop_ are best used when some formatting styles need to be changed for specific plots.  Or to alternate between formatting styles.

## Examples


```python
PlotHelper.SetSettings(...)
# Make some plots.
PlotHelper.PushSettings(...)
# Make plots with the new settings.
PlotHelper.PopSettings()
# Make more plots with the original settings.
```

# Format
_Format_ does the work of changing the formatting settings (in terms of _matplotlib_, this means changing the _rcParams_).  Technically, this only needs to be called after using _SetSettings_ or _PushSettings_ is called.  However, it is recommended as a best practice to call it at the start of all plotting functions.  This ensures the plot will be created the same way every time, even if the _rcParmas_ were inadvertently changed elsewhere.

# ResetSettings
_ResetSettings_ restores the original, built-in settings and erases settings provided by _SetSettings_.

# Best Practices
* Use _SetSettings_ to establish the formatting.
* Within plotting functions, call _PlotHelper.Format().
* Within plotting functions, do not modify the _rcPararms_.  Instead, use keyword arguments or call functions on the created objects.
* If the settings must be temporarily changed, use _PushSettings_.
* Pair every _SetSettings_ and _PushSettings_ with a _PopSettings_.
* Avoid specifying the formatting when possible.  When the formatting must be specified, try to make it as flexible as possible.  Allowing sizes to be scaled with _PlotHelper.formatSettings.Scale_ creates a lot of flexibility.
* Do not create a _mplstyle_ file for every style required.  When only minor changes are required use an existing _mplstyle_ file and use _overrides_ to modify the required settings.
* Do create a _mplstyle_ file when a style must be standardized across a large number of projects.