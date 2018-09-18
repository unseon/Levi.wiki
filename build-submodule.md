build submodule


C:
md e2
cd e2
git clone git://code.qt.io/qt/qt5.git
cd qt5
git checkout -b 5.11.1 v5.11.1
git submodule init qt3d qtbase qtdeclarative qtgraphicaleffects qtquickcontrols qtquickcontrols2 qtsvg qtxmlpatterns
git submodule update --recursive

cd \e2
md build-qt5-mingw32
cd build-qt5-mingw32


set PATH=C:\Qt\Tools\mingw530_32\bin;%PATH%
set PATH=C:\Python27;%PATH%

C:\e2\qt5\configure -developer-build -confirm-license -commercial -prefix C:\e2\mingw32stage -nomake examples -nomake tests -no-dbus -opengl desktop -skip qtactiveqt -skip qtandroidextras -skip qtcanvas3d -skip qtcharts -skip qtconnectivity -skip qtdatavis3d -skip qtdoc -skip qtdocgallery -skip qtfeedback -skip qtgamepad -skip qtimageformats -skip qtlocation -skip qtmacextras -skip qtmultimedia -skip qtnetworkauth -skip qtpim -skip qtpurchasing -skip qtqa -skip qtquick1 -skip qtremoteobjects -skip qtrepotools -skip qtscript -skip qtscxml -skip qtsensors -skip qtserialbus -skip qtserialport -skip qtspeech -skip qtsystems -skip qttools -skip qttranslations -skip qtvirtualkeyboard -skip qtwayland -skip qtwebchannel -skip qtwebengine -skip qtwebglplugin -skip qtwebsockets -skip qtwebview -skip qtwinextras -skip qtx11extras

mingw32-make -j4