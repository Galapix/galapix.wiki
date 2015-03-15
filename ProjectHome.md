# Galapix #
<a href='http://flattr.com/thing/5682/Galapix-An-image-viewer-for-very-large-collections-of-images'>
<img src='http://api.flattr.com/button/button-static-50x60.png' align='right' border='0' title='Flattr this' /></a>
Galapix is a simple zoomable image viewer or browser ([ZUI](http://en.wikipedia.org/wiki/Zooming_user_interface)) that allows you to directly zoom into large collection of tens of thousand of images from tiny thumbnails down to the images original size, modelessly and fluently with short load times and no loss of interactivity. It accomplishes this by keeping a tile cache which stores not only thumbnails for one size, but thumbnails of many different sizes. It can also be used to view gigapixel scale images.

![![](http://galapix.googlecode.com/svn/trunk/htdocs/images/galapix-scale3_thumb.jpg)](http://galapix.googlecode.com/svn/trunk/htdocs/images/galapix-scale3.jpg)
![![](http://galapix.googlecode.com/svn/trunk/htdocs/images/galapix-scale2_thumb.jpg)](http://galapix.googlecode.com/svn/trunk/htdocs/images/galapix-scale2.jpg)
![![](http://galapix.googlecode.com/svn/trunk/htdocs/images/galapix-scale1_thumb.jpg)](http://galapix.googlecode.com/svn/trunk/htdocs/images/galapix-scale1.jpg)
![![](http://galapix.googlecode.com/svn/trunk/htdocs/images/galapix-scale0_thumb.jpg)](http://galapix.googlecode.com/svn/trunk/htdocs/images/galapix-scale0.jpg)

## Videos ##
  * [Galapix Video Demonstration](http://de.youtube.com/watch?v=3_3qKawc2DM)
  * [Galapix Video Demonstration using BigBuckBunny](http://de.youtube.com/watch?v=OJz0dz3oG-Q)

## Required Libraries and Tools ##

  * [SQlite](http://www.sqlite.org/)
  * [libjpeg](http://www.ijg.org/)
  * [scons](http://www.scons.org/)
  * [OpenGL](http://www.opengl.org)
  * [OpenGL Extension Wrangler Library - GLEW](http://glew.sourceforge.net/)

## Running ##

galapix comes with a number of sub commands, allowing the user to either
view images or pre generate thumbnails. The most basic command is:

`./galapix view [FILES]...`

Which display the given files. To pregenerate only the small
thumbnails you use:

`./galapix thumbgen [FILES]...`

To generate not only the small thumbnails, but all tiles you use:

`./galapix prepare [FILES]...`

The other available commands are mostly for debugging and have little
actualy use.

When you do not supply a list of files galapix will display all files in
the database.

Via the -d flag you can specifiy a database, so that you can have
different databases for different files.

## Keyboard Commands ##

| **Key** | **Function** |
|:--------|:-------------|
| F11 | toggle fullscreen |
| t | toggle trackball mode |
| 1 | layout images 4:3 |
| 2 | layout images 16:9 |
| g | toggle grid |
| Page Up | increase gamma |
| Page Down | increase gamma |
| space | print the currently visible images to stdout |

## Space Navigator Support ##

galapix supports the Space Navigator via the Open Source spacenavd daemon:

  * http://spacenav.sourceforge.net

The 3Dconnexion's official 3dxsrv daemon is not supported, neither is
directly reading from /dev/input/eventX.

## Links ##

  * [Eaglemode - An Open Source ZUI file manager](http://eaglemode.sourceforge.net/)