## Install IntelliJ IDE
https://www.jetbrains.com/idea/download/#section=windows

## Install HaskForce IntelliJ plugin
http://haskforce.com/

## Install Stack 
https://docs.haskellstack.org/en/stable/README/

## Setting up
1. `File -> New -> Project from version control -> Github`
2. Using CMD/terminal navigate to the `cobalt/compiler` directory 
3. Run `stack build` 
4. Run `stack exec compiler-exe` to run the the main function in `app/Main`. This currently compiles a `cobalt_src` directory and outputs them to `compiler-tester/src`. This allows for viewing of the generated Java code and executing of the generated code in a separate module. Soon this will be moved to testing when end-to-end testing is ready. 
5. Run `stack test` to execute all tests. 
