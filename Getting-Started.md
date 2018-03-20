## Opening the project
##### IntelliJ
File->New->Project from version control->GitHub  
Git Repository URL (The project repository URL)  
Parent Directory (Where you would like to store the project)  
Click OK  
Select Gradle on the right panel.   
Press the refresh all Gradle projects button.  

## Running the application. 
As program arguments you need an input folder, output folder and bytecode build folder. These are set as default but if you would like to specify your own directories use this:
```
"cobalt_source" "src/main/java" "build/classes/main"
```
Run the "Runtime.scala" file to execute the application. (Currently converting Runtime.java to Runtime.scala)

## Debugging
Open the generated class file to decompile the code and check the code was generated correctly. 