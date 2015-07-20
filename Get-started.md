# Level 1

The quickest way to give a try to jme3_xbuf : blender_io_xbuf + jme3_xbuf_viewer.

1. jme3_xbuf_viewer: a pre-configured application ready to connect to blender
  1. install java 8
  2. dowload [jme3_xbuf_viewer-201507192026.tar.gz](https://github.com/xbuf/jme3_xbuf/releases/download/0.4.0/jme3_xbuf_viewer-201507192026.tar.gz)
  3. unarchive + run launch (or launch.exe)
  4. now you have a jme application with:
    * jme3_xbuf_loader: to load xbuf data
    * jme3_xbuf_remote: to receive command and xbuf data over network (from blender)
    * [davidB/jme3_ext_spatial_explorer](https://github.com/davidB/jme3_ext_spatial_explorer): to have a javafx interface to explore the scene
2. on [blender 2.73+](http://www.blender.org/)
  1. download **zip** of blender_io_xbuf:
    * from [releases](https://github.com/xbuf/blender_io_xbuf/releases), eg: version [0.5.1](https://github.com/xbuf/blender_io_xbuf/archive/0.5.1.zip)
    * or the latest WIP version via "Download ZIP" button on [project page](https://github.com/xbuf/blender_io_xbuf)
  2. install add-on into blender
    * File > User Preferences ... > Addons > Install from file ...
    * select the downloaded zip file
    * enable the plugin **Import-Export: Xbuf Exporter & Render Engine** (check the checkbox)
  3. Open or create a model
  4. select "xbuf" in the render engine combobox (top)
  5. check the render properties (eg: the directory where to export images,...)
  6. in the 3D view select "viewport shading : rendered" could take/freeze a moment to trandfert the initial data.
  7. You should see your model rendered via jme inside blender viewport 