This document describes how to set up JDK on your machine. 

Note: JDK and JRE are two different things. You may have JRE installed on your machine but not JDK, to check if JDK and a correct version is installed properly, follow the instruction in the [Check JDK version](#checkJdkVersion) section.

* Download OpenJDK for your OS. JDK 13: https://jdk.java.net/13/
# Windows 
* Unzip the file.
* Create a folder `C:\Program Files\Java` if it's not already there
* Move the unzipped directory to `C:\Program Files\Java`
* Open the Command Line (Start -> type `cmd` to Run) 
* Add the bin directory contained in your OpenJDK 11 for Windows installation path to the `%PATH%` environment variable:`setx /m PATH "%PATH%;C:\Progra~1\Java\jdk-13.0.1\bin"`
# Mac

# Check JDK version<a name="checkJdkVersion"></a>