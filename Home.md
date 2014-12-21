Welcome to the **pyglui** wiki - a `Cython` powered `OpenGL` GUI. 

We started this project out of necessity. We were searching for a lightweight and robust OpenGL GUI that works across platforms, written in `Python`. There are a few fully featured frameworks with great tools available to Python developers who want to develop an app (see [Kivy](http://kivy.org/)) - but our project required more control (and multiprocess support), additionally we required a GUI that we could just plug into our existing codebase and swap out/update when necessary. 

This project under active development - please see the issues to see what we're working on daily.

![](https://raw.github.com/wiki/pupil-labs/pyglui/media/demo_screenshot_20141221.png)
Demo screenshot as of *2014-12-21*

Some notes:
  - Similar to [AntTweakBar (ATB)](http://anttweakbar.sourceforge.net/doc/) but truly Python compatible - this means no need for ctyped variables.
  - Uses render-to-texture for ultra low cpu when static. 
  - Designed to be used with `glfw` but should also run with other window managers as well. 
  - Requires `OpenGL 1.1` with extensions for blending and framebufferobjects (FBO). 
  - Uses [pyfontstash](https://github.com/pupil-labs/pyfontstash) for rendering text

## Install
  - clone with the `--recursive` flag to make sure you clone the submodules
  - Open your terminal and `python setup.py install`

## Demo
Try out the demo in the `/example` directory.  
  - `python example.py`
  