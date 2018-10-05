This wiki will serve as some notes for cesium-terrain-builder

# Compile & Building cesium-terrain-builder
### Prerequisites
I built this application using:
* [MSVC 2017 Community](https://visualstudio.microsoft.com/downloads/)
* [GDAL 2.3.1](http://www.gisinternals.com/release.php)
* [ZLIB 1.2.8](https://www.bruot.org/hp/libraries/)
* [sqlite3](https://www.sqlite.org/download.html)

### Compilation
* Use the VS2017 x64 Developer command line
* Navigate to the project directory
** `c:\dev\cesium-terrain-builder>mkdir build`
** `c:\dev\cesium-terrain-builder>cd build`
* Use MSVC's already available `cmake` command
** `c:\dev\cesium-terrain-builder\build>cmake .. -G "Visual Studio 15 2017 Win64"`
