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
* Unarchive the file by executing `tar xf openjdk-13_osx-x64_bin.tar.gz`
* Move the directory to the location where Mac OS searches for Java. `sudo mv jdk-13.jdk /Library/Java/JavaVirtualMachines/`

# Check JDK version<a name="checkJdkVersion"></a>
## Windows
From the command prompt, run `java.exe -version`<br>
You should get:
```
penjdk version "13" 2019-09-17
OpenJDK Runtime Environment (build 13+33)
OpenJDK 64-Bit Server VM (build 13+33, mixed mode, sharing)
```
From the command prompt, run `javac.exe -version`<br>
You should get
`javac 13.0.1`
## Mac
From the terminal, run `java -version` <br>
You should get:
```
penjdk version "13" 2019-09-17
OpenJDK Runtime Environment (build 13+33)
OpenJDK 64-Bit Server VM (build 13+33, mixed mode, sharing)
```
From the terminal, run `javac -version` <br>
You should get
`javac 13.0.1`
