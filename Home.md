### What is mzqLibrary/mzqViewer

[mzQuantML](http://www.psidev.info/mzquantml) is an XML-based format that captures extensive information from quantitative proteomics experiments. The mzqLibrary project intends to develop a set of easy-to-use post-processing APIs/applications to facilitate utilizing the standard in the field.

The mzqLibrary is build in one single .jar file which can be use directly from any command line terminal.

The mzqViewer is a user-friendly interface build on top of mzqLibrary and provides more visualisation routines on mzQuantML files apart from basic mzqLibrary routines.

The mzqLibrary command line GUI can be initialised from mzqViewer menu and performs the same routines as mzqLibrary jar file.

Before running mzqViewer, please follow the step below in **How to run mzqViewer with R**.

### How to use mzqLibrary

To run the mzqLibrary from the command line, the following command structure and order must be used:
java -jar "path_to_jar\mzqLibrary-[version].jar" FUNCTION INPUT_FILE OUTPUT_FILE PARAMS

where FUNCTION(s) are listed in Summary Table

For more detail of using mzqLibrary, please download the user guide [![User guide](https://github.com/PGB-LIV/mzqLibrary/blob/master/src/images/user_guide.png?raw=true)](https://github.com/PGB-LIV/mzqLibrary/blob/master/documentation/MzqLibraryUserGuide.docx?raw=true).

### How to use mzqLibrary demo file

We have provide a batch file to demonstrate how to use mzqLibrary routines from command line. The file name is mzqLibrary-demo.bat in the unzipped download file.

The batch file includes a pipeline build from a series of mzqLibrary routines to convert Progenesis output files into an .mzq file (excludes Progenesis normalised measurement), calculate the normalised measurement based on peptide raw abundance, group the protein and calculate their raw and normalised abundance, calculate the Anova p-value of each protein group on different conditions, and finally convert the .mzq file to .mztab file. All the output file will be save in the DemoOutputs folder.

To help user verify their output, we uploaded our results from the batch pipeline to mzqLibrary-1.0-beta-DemoOutputs.zip.

### How to run mzqViewer with R

Minimum requirements:
* Java 8 Runtime Environment
* For R related routines to work, the following are required:
    * R project
    * JRI (bundled in rJava)

The mzqViewer is developed using JavaFX8. The minimum requirement to successfully run the viewer is to install any version of the Java 8.

After unzipping the mzqLibrary-version.zip file, double click mzqViewer-version.bat, the batch file will check if Java 8 is installed and the mzqViewer window will start if Java 8 is installed. All the non-R related functions will work as normal. Even if users try to run R related functions, message box will pop up and show instructions.

The mzqViewer can perform some statistic routines (e.g. heat map) based on R language by calling [JRI](http://www.rforge.net/rJava/) API. The mzqViewer is also the gateway to call up the mzqLibrary command line GUI window. Please follow the steps below to install required files and libraries before using R related functions in mzqViewer:

1. Install R 

    Download the latest version of R project from http://cran.r-project.org/mirrors.html and install. There are detailed guides of installing R on various OS http://cran.r-project.org/manuals.html.

1. Install JRI 

    Run install.packages('rJava') either in R GUI or command line to install the rJava library (rJava and JRI used to be separated library. JRI is now bundled in rJava). To locate JRI folder installed with rJava, use system.file("jri",package="rJava") in R
<img src='https://github.com/PGB-LIV/mzqLibrary/blob/master/src/images/install_rJava.png' align='center' height='500' />

1. Find out if the PC is 32 bit or 64 bit. 
    http://windows.microsoft.com/en-GB/windows7/find-out-32-or-64-bit

1. Set up environment variables (Windows only). Add the path to R.dll and jri.dll into the system variable 'Path' (see figures below). For example, on a 64 bit PC, the R.dll is in folder 'C:\Program Files\R-3.1\bin\x64' and jri.dll is in folder 'C:\Program Files\R-3.1\library\rJava\jri\x64' or 'C:\Users\myusrname\Documents\R\win-library\3.1\rJava\jri\x64', then adds these two paths into the 'Path' variable, separated by semicolon. On a 32 bit PC, the dll files are in a folder with name "i386" instead of "x64".


<img src='https://github.com/PGB-LIV/mzqLibrary/blob/master/src/images/mzqLibrary-set-up-1.png' align='center' height='500' /> 

<img src='https://github.com/PGB-LIV/mzqLibrary/blob/master/src/images/mzqLibrary-set-up-2.png' align='center' height='500' />

<img src='https://github.com/PGB-LIV/mzqLibrary/blob/master/src/images/mzqLibrary-set-up-3.png' />

### FAQ

**1. Q: What happens when I click 'mzqViewer-1.0.bat' and see the following error messages?**

    Exception in thread "main" java.lang.NoClassDefFoundError: javafx/application/Application at
    java.lang.ClassLoader.defineClass1(Native Method) at java.lang.ClassLoader.defineClass(Unknown Source) at
    java.security.SecureClassLoader.defineClass(Unknown Source) at java.net.URLClassLoader.defineClass(Unknown Source) at 
    java.net.URLClassLoader.access$100(Unknown Source) at java.net.URLClassLoader$1.run(Unknown Source) at 
    java.net.URLClassLoader$1.run(Unknown Source) at java.security.AccessController.doPrivileged(Native Method) at 
    java.net.URLClassLoader.findClass(Unknown Source) at java.lang.ClassLoader.loadClass(Unknown Source) at 
    sun.misc.Launcher$AppClassLoader.loadClass(Unknown Source) at java.lang.ClassLoader.loadClass(Unknown Source) at 
    sun.launcher.LauncherHelper.checkAndLoadMain(Unknown Source) Caused by: java.lang.ClassNotFoundException: 
    javafx.application.Application at java.net.URLClassLoader$1.run(Unknown Source) at 
    java.net.URLClassLoader$1.run(Unknown Source) at java.security.AccessController.doPrivileged(Native Method) at 
    java.net.URLClassLoader.findClass(Unknown Source) at java.lang.ClassLoader.loadClass(Unknown Source) at 
    sun.misc.Launcher$AppClassLoader.loadClass(Unknown Source) at java.lang.ClassLoader.loadClass(Unknown Source) ... 13 more

    
**A: The minimum required Java version is 8 to run mzqViewer. Please install the latest [Java](https://java.com/en/download/index.jsp).**