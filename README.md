\# jlox – Tree-Walk Interpreter



A Java implementation of the \*\*Lox programming language\*\*, following the tree-walk interpreter approach described in \[\*Crafting Interpreters\*](https://craftinginterpreters.com/) by Robert Nystrom.



This project is a hands-on exploration of programming language implementation, covering lexical analysis, parsing, abstract syntax trees, and interpretation.



\## About the Project



Lox is a dynamically typed programming language designed for learning how interpreters work.



This project implements \*\*jlox\*\*, the Java-based tree-walk interpreter from \*Crafting Interpreters\*. The goal is to understand how source code is transformed into tokens, parsed into an abstract syntax tree (AST), and ultimately executed.



\## Technologies Used



\- \*\*Language:\*\* Java

\- \*\*Concepts:\*\* Compiler design, lexical analysis, parsing, abstract syntax trees, tree-walk interpretation

\- \*\*Reference:\*\* \*Crafting Interpreters\* by Robert Nystrom



\## Project Structure



```text

Interpreter/

└── src/

&#x20;   ├── com/

&#x20;   │   └── craftinginterpreters/

&#x20;   │       ├── Lox.java

&#x20;   │       ├── Scanner.java

&#x20;   │       ├── Token.java

&#x20;   │       ├── TokenType.java

&#x20;   │       └── test.lox

&#x20;   └── module-info.java

```





\## Getting Started



\### Prerequisites



\- Java Development Kit (JDK)

\- Command Prompt or terminal



\### Compile the Project



From the project root directory, run:



```bash

javac -d out src/com/craftinginterpreters/\*.java

```



\### Run a Lox Script



```bash

java -cp out com.craftinginterpreters.Lox src/com/craftinginterpreters/test.lox

```



\### Start the Interactive Prompt



```bash

java -cp out com.craftinginterpreters.Lox

```



\## Example Lox Code



```lox

// Variables

var name = "Lox";

var age = 25;



// Print statements

print name;

print age;

```



\*\*Note:\*\* The project is currently under development. At the current stage, the scanner tokenizes Lox source code and prints the resulting tokens. Execution of Lox programs will be implemented in subsequent stages.



\## Learning Goals



Through this project, I aim to:



\- Understand how programming languages process source code.

\- Learn how lexical analysis and parsing work.

\- Build and traverse abstract syntax trees.

\- Understand how interpreters evaluate expressions and execute statements.

\- Explore runtime environments, functions, and object-oriented language features.



\## Reference



This project follows the concepts and implementation approach presented in:



\*\*Crafting Interpreters\*\* – Robert Nystrom  

https://craftinginterpreters.com/



This is an independent educational implementation and is not an official repository of the book or its author.



\---



\*Built as a learning project to understand programming language implementation and interpreter design.\*

