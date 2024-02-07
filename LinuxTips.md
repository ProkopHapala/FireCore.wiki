* [Gnome : open with AppImage](https://askubuntu.com/questions/1367121/how-to-ad-appimage-to-open-with-menu)
   * in `~/.local/share/applications` has to be `inkscape.desktop` with line `Exec=/home/prokop/SW/Inkscape-091e20e-x86_64.AppImage  %f`, notice the %f button, that is the key to be able open a file with it. 
```
[Desktop Entry]
Type=Application
Name=Inkscape
GenericName=Inkscape
Comment=Open-source software prototyping platform
Exec=/home/prokop/SW/Inkscape-091e20e-x86_64.AppImage %f
Icon=processing-pde
Terminal=false
Categories=Graphics;IDE;Programming;
MimeType=text/x-processing;
Keywords=graphics;vector;
StartupWMClass=processing-app-ui-Splash
```