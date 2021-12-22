# Coding Standard Of Tuition Media System 

## Coding Standard Includes:

➢ Naming conventions for local variables, global variables, constants and functions<br>
➢ Standard headers for different modules<br>
➢ Single Responsibility Principle<br>
➢ Small Methods<br>
➢ Duplication<br>
➢ Variables/Methods Declaration<br>
➢ Structure your code correctly<br>
➢ Provide global exception handling<br>
➢ Keep this simple and Stupid<br>

### 1.Naming conventions for local variables, global variables, constants and functions:
Some of the naming conventions are given below:

• Meaningful and understandable variables name helps anyone to understand the reason of using
it.<br>
• Local variables should be named using camel case lettering starting with small letter **(e.g. localData)** whereas Global variables names should start with a capital letter **(e.g. GlobalData)**. Constant names should be formed using capital letters only **(e.g. CONSDATA).** <br>
• It is better to avoid the use of digits in variable names.<br>
• The names of the function should be written in camel case starting with small letters.<br>
• The name of the function must describe the reason of using the function clearly and briefly.<br>
**Example:**

>     string StudentInformation;
>     static final double SALARY=4500;
>     public class Main {
>     public static void main(String[] args) {
>     string teacherName;
>     int teacherAge;}
>     }    


### 2.Standard headers for different modules:
For better understanding and maintenance of the code, the header of different modules should follow some standard format and information. The header format must contain below things that is being used in various companies:<br>
• Name of the module<br>
• Date of module creation<br>
• Author of the module<br>
• Modification history<br>
• Synopsis of the module about what the module does<br>
• Different functions supported in the module along with their input output parameters<br>
• Global variables accessed or modified by the module<br>
### 3. Single Responsibility Principle: 
One method should be responsible only for one action, it should do it well and do it only. Reduce coupling, if our method does two or three different things at a time then we should consider splitting the functionality.<br>

### 4. Small Methods: 
There is not a standard pattern for method length among the developers. Someone can say 5, in some cases even 20 lines of code is okay. Just try to make methods as small as possible.<br>
### 5. Duplication: 
Avoid code duplication. If we cannot reuse a method in other place then probably this method is bad and we should consider a better way to write this method. Use Abstraction to abstract common things in one place.
### 6. Variables/Methods Declaration:
• Encapsulate the code you feel might changed in future.<br>
• Make variable and methods private by default and increasing access step by step like from a private to protected and not public.<br>
• Classes, methods or functions should be Open for extension and Closed for modification(Open Closed Design Principle).<br>
### 7. Structure your code correctly:
• Default packages not allowed. It can cause particular problems for Spring Boot applications that use the** @ComponentScan**, **@EntityScan** or **@SpringBootApplication** annotations since every class from every jar is read.<br>
• All variables in the class should be declared at the top of the class.<br>
• If variable is used only in one method then it would be better to declare it as a local variable of this method.<br>
• Methods should be declared in the same order as they are used (from top to bottom).<br>
• More important methods should be declared at the top of a class and minor methods at the
end.<br>
• Keep your Application.java (your entry Class) in the top-level source directory.<br>
### 8. Provide global exception handling: 
We need a consistent way of dealing with exceptions.<br>
### 9. Keep it simple and Stupid:
• Don’t write complex code.<br>
• Don’t write code when you are tired or in a bad mood.<br>
• Optimization vs Readability, always write code that simple to read and which will be understandable for developers. Because time and resources that will be spent on hard readable code will be much higher than what you get from optimization.<br>
• Commit messages should describe both what the commit changes and how it does it.<br>
• ARCHITECTURE FIRST, writing code without thinking of its architecture is useless in the same way as dreaming about your desires without a plan of achieving them.

