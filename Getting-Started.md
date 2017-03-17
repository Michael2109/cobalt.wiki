## Opening the project
##### IntelliJ
File->New->Project from version control->GitHub  
Git Repository URL (The project repository URL)  
Parent Directory (Where you would like to store the project)  
Click OK  
Select Gradle on the right panel.   
Press the refresh all Gradle projects button.  

## Running the application. 
As program arguments you need an input folder, output folder and bytecode build folder.   
The arguments are as specified:
```
"cobalt_source" "src/main/java" "build/classes/main"
```
Run the "Runtime.java" file to execute the application. (Currently converting Runtime.java to Runtime.scala)

## Debugging
Open the generated class file to decompile the code and check the code was generated correctly. 