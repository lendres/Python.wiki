# Introduction
The library adopts the practice of _Separation of Interests_ in regard to formatting plots.  Conceptually, this means the formatting is removed from the creation of plots.  This simplifies the creation of plots by requiring less code writing, declutters the plot functions by removing code from them, and allows the formatting to be changed as necessary without creating new plot functions.

Conceptually, this means removing all the formatting commands from the plot functions.  As a matter of practicality, this is not possible.  It would be too restrictive in its use.  Therefore, while the majority of the formatting is done upfront, in-function formatting methods are provided.

This page describes how to utilize all the formatting mechanisms to achieve the best results.

# SetSettings, PushSettings, and PopSettings
To establish or temporarily change the format settings, the functions
```python
PlotHelper.SetSettings(...)
PlotHelper.PushSettings(...)
PlotHelper.PopSettings()
```
are used.
## SetSettings
_SetSettings_ is used to overwrite all the existing settings.  It is best used at the very beginning of your project.  Note that while all the settings are overridden, they can be restored with _PopSettings_.

## PushSettings
_PushSettings_ is used to overwrite some settings while retaining the remaining.  It is best used when some formatting styles need to be changed for specific plots.  The original settings can be restored with _PopSettings_.

## PopSettings
_PopSettings_ restores the last settings that were in effect when the last call to _SetSettings_ or _PushSettings_ was made.

