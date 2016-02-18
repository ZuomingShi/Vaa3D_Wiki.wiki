<font size='5'> <b>Zuoming's annotations for building on Windows7 x64 are in bold</b> </font>
<br>
<b>
<br>
Zuoming's notes on selecting between the two methods and using new VS versions:<br>
The two provided Windows methods rely on VS 2008 and VS 2010 respectively. <br>
For now, the VS 2008 method is recommended. The plugin creator seems unstable in the VS2010 method.<br>
It is possible to use VS 2013 as an IDE in the first method but somehow not the second. Note that we would essentially doing the same thing, just in a different IDE. To do so, there is one extra step of setting platform toolset to "Visual Studio 2008 (v90)" in the properties page of the V3D project. The executable yielded this way looks and behaves the same as one compiled in VS2008, but as this can't be verified, do it at your own risk.
</b>



# <font color='red'>Build From Source</font>

## <font color='blue'> PREREQUISITES: Qt and C++ compilier </font>

You should have both Qt and C++ compiler ready on your system.

You can get Qt from

```
http://qt-project.org/downloads
```

---

_Supported Qt versions_<br><br>
<b>Z: Skip this step, each of the install methods has it's own recommended Qt version.</b>
Note, some of the newer versions of Qt (e.g. Qt 4.8.7 +) might not be compatible with some of operating systems (e.g. Mac 10.10). To avoid these problems, you can download a relatively stable  Qt version, e.g. 4.8.6, from the following link.<br>
<br>
<pre><code>https://download.qt.io/archive/qt/<br>
</code></pre>

In case you cannot compile the required Qt library with the latest Command Line Tools (XCode 6.0 or higher), you can grab a pre-compiled binary library, which has been tested for most common OS platforms using the  qmake and shell script (when building using CMake, qt 4.7.1 may not work with some of the default c++ compilers, for example Mac OS X 10.9.5 and its LLVM 3.5) ,  as follows:<br>
<br>
<hr />
<i>for Unix (Mac OS and Linux)</i><br><br>

1. (Mac only ) Download the precompiled Qt 4.7.1 library from <a href='http://home.penglab.com/tmp/qt7.tar.gz'>this</a> link<br>
<br>
2. Unpack it to <code>/usr/local/Trolltech</code> such that your qmake path is <code>/usr/local/Trolltech/Qt-4.7.1/bin/qmake</code>.<br>
<br>
3. Permanently add your qmake path to the system path:<br>
<ul><li>open the Terminal and go to your <code>home</code> directory<br>
</li><li>create (or edit) the <code>.bash_profile</code> file with a command line editor (e.g. <code>nano</code>)<br>
<pre><code>  nano .bash_profile<br>
</code></pre>
</li><li>add the line<br>
<pre><code>  export PATH="/usr/local/Trolltech/Qt-4.7.1/bin:$PATH"<br>
</code></pre>
</li></ul><blockquote>which declares the new location <code>/usr/local/Trolltech/Qt-4.7.1/bin</code> as well as the original path declared as <code>$PATH</code>.<br>
</blockquote><ul><li>save the file in <code>nano</code> by clicking <code>control+o</code> and confirming the name of the file is <code>.bash_profile</code> by hitting return. And the <code>control+x</code> to exit <code>nano</code>
</li><li>relaunch the Terminal and check that your <code>qmake</code> works by typing<br>
<pre><code>  qmake --version<br>
</code></pre>
</li></ul><blockquote>which should produce<br>
<pre><code> QMake version 2.01a<br>
 Using Qt version 4.7.1 in /usr/local/Trolltech/Qt-4.7.1/lib<br>
</code></pre></blockquote>



<b>Note</b>:<br>
<br>
For those who have installed Qtlib using Qt Installer directly, and at the same time also have other Qt versions installed, the computer might be messed up in a way it might not be clear which Qt library would be linked during building.  To resolve the issue, one can revise the  corresponding building script (build.macx for Mac and build.linux for Linux) by adding the following statements at the beginning (let's use Qt 4.7.1 as an example)<br>
<br>
<pre><code>QT4=&lt;QT_4.7.1_PATH&gt;<br>
PATH=$QT4/bin:$PATH<br>
QMAKESPEC=$QT4/mkspecs/&lt;spec&gt;<br>
</code></pre>

Here <QT_4.7.1_PATH> is the placeholder for the directory where Qt 4.7.1 is installed and <code>&lt;spec</code>> is the placeholder for specification. For example, <code>&lt;spec</code>> can be macx-g++ for Mac OS and linux-g++ for Linux, depending on what C++ complier you want to use.<br>
<br>
<br>
<br>
<hr />
<i>for <code>Windows</code></i><br><br>
In case you cannot compile the required Qt library on Windows, you can get Qt from a different site directly:<br>
<br>
1. Download Qt 4.6 (or whatever latest version) from the following website<br>
<br>
<pre><code>http://code.google.com/p/qt-msvc-installer/ <br>
</code></pre>

Ensure that if you have a 32bit system, you will need the 32bit installer; if you have a 64bit Windows system, you should download the 64bit installer.<br>
<br>
2. Add Qt’s bin directory to your system PATH environment variable, so that on a command line window you can find “qmake” command. 3. Select and run the 32bit or 64bit command line Terminal in the Visual Studio 2008 (or similar compilers) folder. This will give you a command line window.<br>
<br><br>


<h2><font color='blue'>Download Source Code and Build  </font></h2>

You need to check out source code from two  SVN code repositories, one for main Vaa3D code and one for some released plugins. You can following the instructions for both Vaa3D program and its default plugins.<br>
<br>
First, make sure you have <a href='http://en.wikipedia.org/wiki/Apache_Subversion'>SVN</a> installed.<br>
<br>
<h3>Vaa3D Source Download</h3>
<pre><code>svn co https://svn.janelia.org/penglab/projects/vaa3d/trunk v3d_external<br>
svn co https://svn.janelia.org/penglab/projects/vaa3d_tools vaa3d_tools<br>
</code></pre>


<h3>Setup Symbolic Directory links for Building Plugins</h3>
The vaa3d_tools contains the majority of the plugins. The plugin sources are separated from the trunk, so in order to build the plugins in vaa3d_tools into the main program using QMake (If you are using CMake, you don't need to set up the folder cross linkes, you could configure the install directories during CMake configuration time. However, many of the existing plugins can only be built with QMake right now.) The following folder setting needs to be done:<br>
<br>
<hr />
<i>for Unix (Mac OS and Linux)</i><br><br>

<pre><code>cd vaa3d_tools<br>
ln -s ../v3d_external/v3d_main v3d_main<br>
ln -s ../v3d_external/bin bin<br>
cd ../v3d_external<br>
ln -s ../vaa3d_tools/released_plugins released_plugins_more<br>
</code></pre>

<hr />
<i>for Windows</i><br><br>

<pre><code>cd vaa3d_tools<br>
mklink /j  v3d_main ..\v3d_external\v3d_main<br>
mklink /j  bin ..\v3d_external\bin<br>
cd ..\v3d_external<br>
mklink /j  released_plugins_more  ..\vaa3d_tools\released_plugins<br>
</code></pre>

<h3>Build Instructions</h3>
<hr />
<i>for Unix (Mac OS and Linux)</i><br><br>
<pre><code><br>
build.macx -B -m -j4<br>
# or running the alterative for Linux<br>
# build.linux -B -j4<br>
</code></pre>



The last few lines create symbolic links for necessary header files and output plugins.<br>
<br>
You may replace the "-j4" using "-j8", "-j2", or "-j16", depending on how many CPU cores your have on your machine. Note that the "make" command on some systems (e.g. Ubuntu) may not recognize the "-j" parameter. In such as case, you can just run "build.linux" without that parameter.<br>
<br>
Note that for some Linux systems, such as CentOS, the standard OpenGL and GLUT library files might be missing. Thus Vaa3D might have some trouble to be built. You may need to run the following commands (or sth similar) to first get these files (also note that you may need to do this even before Qt is built and installed, as on Linux the OpenGL support in Qt is dependent on the status of the operating system)<br>
<br>
<pre><code>yum install freeglut<br>
yum install mesa-libGL-devel mesa-libGLU-devel<br>
</code></pre>

On a fresh Linux (e.g. CentOS) system, you may not even have svn, g++, Xext, etc. You can install them via the following commands:<br>
<pre><code>sudo yum install svn<br>
sudo yum install gcc-c++<br>
sudo yum install libXext-devel.x86_64<br>
sudo yum install libXrender-devel.x86_64<br>
</code></pre>

In case you don't know the exact names of the missing system library files, you can try to search using the following command (for the xext example) to figure out the exact name(s).<br>
<pre><code>sudo yum search  xext<br>
sudo yum whatprovides xext<br>
</code></pre>


<hr />
<i>for Windows</i><br><br>

<ol>Check out Vaa3D src from<br>
</ol><blockquote><a href='https://svn.janelia.org/penglab/projects/vaa3d/trunk'>https://svn.janelia.org/penglab/projects/vaa3d/trunk</a></blockquote>


To build Vaa3D (32bit and 64bit) on Windows 7 (64bit) using MS Visual Studio 2008 / Visual C++ Express / etc, please follow the instructions below:<br>
<b>Z: Get visual studio 2008 at http://download.microsoft.com/download/8/1/d/81d3f35e-fa03-485b-953b-ff952e402520/VS2008ProEdition90dayTrialENUX1435622.iso. You will need a virtual drive mounting tool like Daemon Tools.</b>
<br>
<br>
<ol><li>Open "Visual Studio 2008 Command Prompt" (for 32bit building) window or "Visual Studio 2008 x64 Win64 Command Prompt" (for 64bit building) window from "MS Visual Studio 2008 -> Visual Studio Tools" menu item in Windows Start menu<br>
</li><li>Make sure you have the correct Qt 32bit or 64bit versions installed, as the "qmake" command below will have an impact of whether x86 or x86_64 (x64) MSVC project files would be generated! (Note: we recommend you use the Qt 4.7.2 binary downloadable from here <a href='https://qt-msvc-installer.googlecode.com/files/qt-win64-opensource-4.7.2-vs2008.exe'>https://qt-msvc-installer.googlecode.com/files/qt-win64-opensource-4.7.2-vs2008.exe</a> as newer versions of Qt for Windows, e.g. 4.8, seemingly has changed the plugin interface which makes our plugins difficult to unload and re-instantiate!)<br>
<b>Tim: When installing Qt use the default location "C:\Qt\4.7.2_x64\bin" or some other location that doesn't use spaces. A path with spaces will cause this error when building in Visual Studio:<br><code>error PRJ0019: A tool returned an error code from "RCC v3d.qrc"</code></b><br>
</li><li>Make sure you have "boost" library header files in the "v3d_main\common_lib\include" folder. If not, you can copy the "boost" folder into "v3d_main\common_lib\include" after you untar the boost_1_46_0.tar.gz file in the "v3d_main\common_lib\src_packages" folder.<br><b>Z: This and the next two steps can be replaced by downloading the include folder at https://www.nitrc.org/forum/message.php?msg_id=11953 and merging it with the existing include folder in common_lib.</b>
</li><li>Make sure you have libtiff header files in the "v3d_main\common_lib\include" folder. If not, you can extract the all tiff header (.h) files in the "tiff-4.0.2\libtiff" folder after you untar the tiff-4.0.2.tar.gz file in the "v3d_main\common_lib\src_packages" folder.<br>
</li><li>Make sure you have fftw header file (fftw3.h) in  "v3d_main\common_lib\include" folder. If not, you can copy  the header from "fftw_3.3_header" in the "v3d_main\common_lib\src_packages" folder.  Pugins like istitch relies on fftw library.<br>
</li><li>Enter "v3d_main\v3d" folder<br>
</li><li>Run "qmake -tp vc vaa3d_msvc.pro". This command creates a MS Visual Studio 2008 project file "vaa3d_msvc.vcproj" in "v3d_main\v3d" folder<br>
</li><li>Double click "vaa3d_msvc.vcproj" in "v3d_main\v3d" folder and open it in MS Visual Studio 2008<br>
</li><li>Choose building in "Release" mode in MS Visual Studio 2008<br>
</li><li>Choose building in "Win32" (for 32bit building) or "x64" (for 64bit building) mode in vaa3d_msvc Property Pages (by right-click v3d_msvc project icon in the left column in workspace in MS Visual Studio 2008) or just on the toolbar<br><b>Z: The x64 option was initially missing for me, you need to select <New> to create a platform and select x64 as the new platform. Select "Win32" under "copy settings from".</b><br>
<br>
<b>Tim: Need to include hdf5 libraries now. Go to Project Properties... Configuration Properties... Linker... Input... Additional Dependencies... and add these three files:</b><br>
<code>..\common_lib\winlib64\libhdf5.lib</code><br>
<code>..\common_lib\winlib64\libszip.lib</code><br>
<code>..\common_lib\winlib64\libzlib.lib</code><br>
Also add this for release build:<br>
<code>..\common_lib\winlib64\libboost_regex-vc90-mt-1_46.lib</code><br>
or this for debug:<br>
<code>..\common_lib\winlib64\libboost_regex-vc90-mt-gd-1_46.lib</code><br>
<br>
These were downloaded from: https://sourceforge.net/projects/boost/files/boost-binaries/1.46.1/<br>
<br>
<b>You may also need to change \v3d_main\common_lib\include\hdf5\H5pubconf.h line 156, commenting out the define to this:</b><br>
<code>//#define H5_HAVE_INTTYPES_H 1</code><br>
If you're having compile issues with inttypes.<br><br>
</li><li>Choose menu "Build->Build Solution F7" to build the solution. A popup dialog will appear to ask to save solution file for this project. Just click "OK" in this dialog<br>
<b>Z: you may encounter errors about missing stdint.h, if so, copy it from a newer version of Visual Studio (2010 worked for me).</b><br>
<b>Z: running the build immediately afterward worked for me initially but later on produced fatal exceptions on startup. if you encounter this, follow the directions below works.</b><br>
</li><li>Now Vaa3D has been built. You can find the executable from the location "v3d_main\v3d\release\vaa3d_msvc.exe".<br>
</li><li>To run the executable, you will have to make the dependency Qt library files etc available to it. Thus the simplest way is to download the pre-generated binary package of Vaa3D Windows version, unzip the package, and then use the "vaa3d_msvc.exe" file you have just generated to replace the one (with the same file) in the unzipped package (which already have all dependency files included). Of course, since the pre-generated Vaa3D Windows version may be produced from a different Qt version, a different MSVC version, a different Release or Debug version, and may have different Vaa3D plugins, you need to make sure you have consistent files. A simple way is to rebuild everything using your own local settings, and put the necessary files (see the pre-generated binary package for the file list) under the same folder to run!<br>
</li><li>Note that if a previous MSVC solution file already exists, and you constantly have trouble to link to the latest compiling modules successfully, then you may need to manually delete the previously generated MSVC solution file first, and then use the "vaa3d_msvc.vcproj" following the above instructions!</li></ol>

The building method works for both 32bit and 64bit buildings.<br>
<br>
If you are using Visual Studio 2010, then you may need to rebuild Qt before you build Vaa3D.<br>
<br>
<br>
<h1><font color='red'>Additional Instructions on Building Vaa3D</font></h1>

<h2><font color='blue'>Primary Vaa3D build system using shell script and qmake</font></h2>

The following procedure has been working well for us on Mac.  (For Windows builds, use the cmake build system, described in the next section, below).<br>
<br>
<ol><li>Checkout code from SVN Branch Location</li></ol>

<pre><code>    https://svn.janelia.org/penglab/projects/vaa3d/trunk<br>
</code></pre>

<ol><li>Start Qt Creator<br>
</li><li>File -> New File Or Project -> Other Project -> Import Existing Project<br>
</li><li>Name the project (for the files) and choose the development dir<br>
</li><li>Set Add to SVN? to "None"<br>
</li><li>In Qt Creator, on left select Projects and Remove "make all"<br>
</li><li>Add build step: Command is "./build.macx", Command args are "-m -j4" (some of this comes from the README file of the project)</li></ol>

<h2><font color='blue'>Alternate Vaa3D build system using CMake</font></h2>
<h3>Advantages of CMake</h3>

In addition to the shell script/qmake based build system described above, there is a parallel build system based on CMake.  Some of the differences between the qmake and CMake build system are as follows:<br>
<br>
<ul><li>CMake does an "out of source" build by default, meaning that generated files such as object files, binaries, and machine-generated sources are not mixed together in the same directories as the original source code.  Some developers find this approach to be tidier.<br>
</li><li>The same CMake build scripts will work on Windows, Mac, and Linux.  That "build.macx" script in the qmake VAA3D build system is specific to Mac computers.<br>
</li><li>CMake is used with its allied tool CPack to conveniently create platform-specific installers.  This can help create an aura of professionalism.  For example, on the Mac the installer creates a .dmg file that, when opened, shows a license agreement, followed by a convential drag-this-app-to-the-Applications-folder Finder window.<br>
</li><li>The current CMake build system requires the build user to manually build some third party libraries.  This is not so much a fundamental difference between CMake and the build.macx script, as a historical accident of me not having yet written the CMake code to build those libraries automatically.<br>
</li><li>The current CMake build system creates Universal fat binaries that run on both 32-bit and 64-bit Mac systems.  This is one of several ways that the CMake-produced binaries are a bit more portable than the qmake-produced binaries.  Again, this is a historical difference between the two build systems, not a fundamental one.</li></ul>

<h3>Prerequisites for building Vaa3D using CMake on Windows</h3>

<blockquote>Use some Windows machine, where we have already installed all of the prerequisites.</blockquote>

<ol><li>Install Visual Studio 2010 Professional.  You need the "Professional" version to be able to build 64-bit binaries.  NeuronAnnotator needs to be built in 64-bit mode.<br> <b>Z: Get VS2010 Professional here: http://download.microsoft.com/download/4/0/E/40EFE5F6-C7A5-48F7-8402-F3497FABF888/X16-42555VS2010ProTrial1.iso</b>
</li><li>Install CMake. CMake is the meta build system we use for Vaa3D.  Instead of using qmake.<br>
</li><li>Install TortoiseSVN.  TortoiseSVN is a convenient graphical subversion source control client for Windows.<br>
</li><li>Install 7zip.  7zip is a great free tool for unpacking zip, gz, and tar files on Windows.<br>
</li><li>Install NSIS.  NSIS is a free Windows installer maker.  Building the PACKAGE target in our Visual Studio project will create an NSIS Vaa3D installer.<br>
</li><li>Install Perl.  Make sure perl is on your PATH.  I like to use Path Editor to manipulate the Windows path.  Perl is needed for the Qt build from source process.<br>
</li><li>Install fftw.  Don't forget to create the lib files (i.e. follow the directions).  This fast Fourier transform library is used by the Vaa3D istitch plugin.  Add the fftw library location to your PATH.<br> <b>Z: You might find some existing fftw .lib files in winlib64 folder under common_libs, but since their version is unclear it is better to build your own.</b>
</li><li>Install Qt version 4.7.4 built using MSVC10 in 64-bit mode.  You probably need to build it yourself, unless you can find it here or here.  Last time I looked, those sites only had binaries for 32-bit platforms, or for MSVC2008.  You need 64-bit MSVC2010.<br>
</li><li>Unpack the qt source code exactly where you want the binaries to end up.  Because the qmake tool remembers where it was built, and expects to still be there.  Probably build it under "C:\Qt\4.7.4_x64_MSVC2010\"  <a href='ftp://ftp.qt.nokia.com/qt/source/qt-everywhere-opensource-src-4.7.4.zip'>ftp://ftp.qt.nokia.com/qt/source/qt-everywhere-opensource-src-4.7.4.zip</a>
<ul><li>Put the new Qt bin folder on your PATH.<br>
</li><li>Launch the "Visual Studio x64 Win64 Command Prompt" from Start->Microsoft Visual Studio 2010->Visual Studio Tools->Visual Studio x64 Win64 Command Prompt</li></ul></li></ol>

<pre><code>            Follow the build instructions at http://doc.qt.nokia.com/4.7-snapshot/install-win.html.<br>
            cd \Qt\4.74_x64_MSVC2010<br>
            configure<br>
            nmake<br>
</code></pre>


<h3>Process for building Vaa3D using CMake</h3>

<ol><li>Check out Vaa3D source code from the subversion repository, using TortoiseSVN.  URL:<br>
<pre><code>https://svn.janelia.org/penglab/projects/vaa3d/trunk<br>
</code></pre>
</li><li>(Windows) Inside the Vaa3D v3d_main/common_lib/src_packages/ folder,<br>
<ul><li>unpack boost_1_46_0.tar.gz to create the folder boost_1_46_0/ (using 7zip).<br>
</li><li>unpack version 4.0.1 libtiff source code <a href='http://download.osgeo.org/libtiff/tiff-4.0.1.zip'>http://download.osgeo.org/libtiff/tiff-4.0.1.zip</a> to create the folder tiff-4.0.1/<br>
</li></ul></li><li>Create folder "build_cmake" under your top level vaa3d folder.<br>
</li><li>Install Qt if you have not done so already: <a href='http://qt.nokia.com/downloads'>http://qt.nokia.com/downloads</a>)<br>
</li><li>Install cmake if you have not done so already: <a href='http://www.cmake.org/cmake/resources/software.html'>http://www.cmake.org/cmake/resources/software.html</a>
</li><li>Launch the CMake GUI and set the source directory to the development dir, and set the build directory to the build_cmake folder you created in step 2.<br>
</li><li>For Mac OS X 10.8+, please set   CMAKE_CXX_FLAG = -stdlib=libstdc++  ( to avoid QT related errors).<br>
</li><li>Press the "Configure" button.  On Mac, select "Unix Makefiles" as the generator type, when prompted.  (Even if you use Eclipse IDE, select "Unix Makefiles"; trust me).  Troubleshoot any error or warning messages that appear.  This is the point where you might need to manually build some libraries.  Look over the displayed parameter values.<br>
</li><li>Keep pressing "Configure" until the "Generate" button becomes enabled.  Press Generate.<br>
<b>Z: If you encounter issues, check the error log. If you encounter Lnk1123 error, use the procedure here: http://blogs.msdn.com/b/heaths/archive/2011/04/01/visual-c-2010-sp1-compiler-update-for-the-windows-sdk-7-1.aspx and build installed the packages in the order specified by the link.</b><br>
<b>Z: here I encountered issues where I had to set some CMake variables manually. Set you FFTW_INCLUDE_DIR to wherever you have extracted the FFTW official release package. FFTW_LIBRARY should point to the libfftw3f-3.lib you have made.</b>
</li><li>(Windows) Open the new Vaa3D.sln file in the build_cmake folder with Visual Studio 2010 Professional.  In the combobox pulldowns on the toolbar, select "Release" mode and "x64" platform.  In the Solution Explorer panel on the left, right click the ALL_BUILD rule and select "Build".  When that completes, right click the v3d target, and select "Set as Startup Project".  Now type "ctrl-F5" to launch Vaa3D from the IDE.<br>
</li><li>(Mac and Linux) Manually build VAA3D for the first time by opening a Terminal, cd to the build_cmake directory you created, and type "make".<br>
</li><li>Configure your IDE to build VAA3D by issuing the "make" command in the build_cmake directory.<br>
</li><li>(Mac and Linux) If you use Eclipse IDE, follow the instructions at <a href='http://www.itk.org/Wiki/CMake:Eclipse_UNIX_Tutorial'>http://www.itk.org/Wiki/CMake:Eclipse_UNIX_Tutorial</a>, under "Option 2".  Also install the CMake Editor plugin, to get nice CMake syntax highlighting.<br>
</li><li>Build the "package" target to make an installer for your platform.  On linux and Mac, "make package" at the command line.  On windows, build the PACKAGE target in Visual Studio.