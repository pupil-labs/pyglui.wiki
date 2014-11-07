## Overview & Key
This page provides basic design guidelines for `pyglui`. The design guidelines will be explained through a series of diagrams. Refer to the following color key for commonly used pixel dimensions. 

![](https://raw.github.com/wiki/pupil-labs/pyglui/media/pyglui_design_guidelines_09.png) 

## Menus
Menus can contain any number of elements. Elements can be ui elements, like buttons, sliders, switches, etc or even other menus that have their own elements (sub-menus). Each additional sub-menu is indented by the spacing of the menu padding. 

For example, a top level menu that we will call *Menu 0*, is configured to be used with a sidebar control. The three vertical lines for a sidebar configured menu or horizontal lines for top-bar configured menu can be used to expand, collapse, resize, or move menus. Menus are padded as follows:
  - `10 px` on the left, top, and right
  - `20 px` on the bottom

![](https://raw.github.com/wiki/pupil-labs/pyglui/media/pyglui_design_guidelines_03.png)

ui elements or menus can be added to the element space within each menu. 

![](https://raw.github.com/wiki/pupil-labs/pyglui/media/pyglui_design_guidelines_04.png)


## Elements 
Text to come in next commit. 