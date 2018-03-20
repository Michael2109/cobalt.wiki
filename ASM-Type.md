When a method is generated using ASM the type needs to be specified for parameters and returns. Using "String" or "int" doesn't work. Instead the type needs to be converted to the appropriate value.

short = ""
int = "I"
long = "" 
float = ""
double = ""

String = "java/lang/String"
Class = "package/class"