### 1. Installation von MSYS2: http://repo.msys2.org/distrib/x86_64/msys2-x86_64-20190524.exe

### 2. "MSYS2 MinGW 64-bit" über Startmenü starten:
**WICHTIG 64 bit Version, sonst erkennt make das falsche target os und baut libinsane nicht.**

### 3.Update von pacman 
```
pacman -Syu
```

### 4. Installation von Libinsane Dependencies
```
pacman -S \
        make \
        mingw-w64-x86_64-cunit \
        mingw-w64-x86_64-doxygen \
        mingw-w64-x86_64-gcc \
        mingw-w64-x86_64-gobject-introspection \
        mingw-w64-x86_64-meson \
        mingw-w64-x86_64-python3-gobject \
        mingw-w64-x86_64-vala
```


### 5. Installation von git

```
pacman -S git
```

### 7. Installation von meson
```
pacman -S meson
```

### 8. Installation von make toolchain -> ALLES installieren
```
pacman -S base-devel gcc vim pkg-config-
```

### 9. Bauen von Libinsane
```
git clone https://gitlab.gnome.org/World/OpenPaperwork/libinsane.git
cd libinsane
make PREFIX=/mingw64
```

### 10. Installation von Libinsane
```
make install PREFIX=/mingw64
```

### 11. Installation von Pillow
```
pacman -S mingw-w64-x86_64-python-pillow
```



### 12. Testen der Installation:
#### 12.1 test skript kopieren
#### 12.2 Test skript ausführen
```
python test.py
```


### 13. Installation von Pyinstaller
#### 13.1 Download Pyinstaller 
wget https://github.com/pyinstaller/pyinstaller/releases/download/v3.6/PyInstaller-3.6.tar.gz
#### 13.2 Entpacken und installieren
```
tar xf PyInstaller-3.6.tar.gz
cd PyInstaller-3.6/
python setup.py install
```

### 14. Zu bauendes Python File ins home-Verzeichnis kopieren
### 15. Bsp.: scan.py packen
```
PyInstaller scan.py
```

#### 15.1  Damit die exe Lauffähig ist muss
- Der Ordner C:\msys64\mingw64\lib\girepository-1.0 nach ~/dist/scan/lib  
- Diese DLLs müssen nach /dist/scan kopiert werden:
C:\msys64\mingw64\bin\libtre5.dll C:\msys64\mingw64\bin\libsystre0.dll 
C:\msys64\mingw64\bin\libinsane.dll C:\msys64\mingw64\bin\libinsane-gobject.dll     

### 16. Damit scan.py in einer IDE Lauffähig ist muss die Pythonumgebung der IDE auf die von MSYS eingestellt werden: C:\msys64\mingw64\bin\python3.exe


                                                                                  