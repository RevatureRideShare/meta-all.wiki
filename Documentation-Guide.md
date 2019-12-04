Revature Rideshare Documentation and Conventions Guideline
 
Documentation Tools:
1. Doxygen (For Java)
We will use Doxygen to generate Java documentation for our back end code. Above each class, interface, method, and variable, write only normal javadoc comments.
 
Classes –
1.      Comment a brief description for the purpose of the class
2.      Comment the names of any classes that extend it. Start with “Extended by…”
 
Interfaces –
1.      Comment a brief description for the purpose of the interface
2.      Comment the names of each class that implements it. Start with “Implemented by…”
 
Methods –
1.      Comment a detailed description explaining what the method does
2.      For any parameters and/or return values, detail what they require and their purpose
3.      Comment any API’s/Dependencies this method makes use of.
4.      Write an additional comment above any line of code within if deemed necessary. This should depend on the complexity of that line or lines of code. Detailing every line would make documentation longer than necessary to shift through and most things should not require a description.
5.      You do not need to document getters and setters, however you may if you so please.

Variables –
1.      Write a very brief description for the variable explaining what it is.
2.      Optional – Explain what it is used for.
 
Doxygen should be setup within the repository for the project, so no download should be necessary. Here is where it can be found in case it is required for any reason http://www.doxygen.nl/download.html#gitrepos.
Tutorial on usage: https://www.youtube.com/watch?v=44Ja2X_fzv4&t=63s
 
 
2. Compodoc (for Angular)
We will use Compodoc to generate documentation for our front end code. To install, write “npm install -g @compodoc/compodoc. Write /** … */ above each class, function, and variable with descriptions following the below guidelines.
 
Classes –
1.      Comment a brief description for the purpose of the class
2.      Comment the names of any classes that import it. Start with “Imported by…”
 
Functions –
1.      Comment a detailed description explaining what the function does
2.      For any parameters and/or return values, detail what they require and their purpose
3.      Comment any API’s/Dependencies this function makes use of.
4.      Write an additional comment above any line of code within if deemed necessary. This should depend on the complexity of that line or lines of code. Detailing every line would make documentation longer than necessary to shift through and most things should not require a description.
 
Variables –
1.      Write a very brief description for the variable explaining what it is.
2.      Optional – Explain what it is used for.
 
Note: It should not be necessary to comment for HTML and CSS as they are both simple enough to follow and understand on their own. You may write comments above any HTML or CSS if deemed necessary, but it will not be picked up by Compodoc for view.
 
 
 
To run Compodoc, define a script task for it in your package.json.
"scripts": {
  "compodoc": "npx compodoc -p src/tsconfig.app.json"
}
Then run it like a normal NPM script with “npm run compodoc”
 
Here is the Website for Compodoc where additional information and tutorials can be found https://compodoc.app/
 
 
Note: Feel free to comment on any code not defined here like xml or mvnw files.
 
Coding Conventions:
1.       Use camel case to name every variable and method/function. Examples: “carEngine”, “planeTicket”.
2.       Capitalize any class, component, or file name. Examples: “Car”, “PlaneThatCantFly”.
3.       Capitalize any interface name and begin it with “I”. Examples: “ICalculator”, “ICarEngine”.
4.       Do not have excessive white space
5.       Methods/functions should not exceed 20 lines of code. If it is longer than 30 lines of code, it can be broken up into another method/function. This makes reading and debugging easier.
6.       Break functionality up into different layers to loosely couple code as much as possible. Example: using DAO’s, DAOImpl’s, Services, Factories, controllers, driver, Pojo’s, Utilities, etc.
7.       In java, separate code into appropriate packages starting with “com.revature”. Examples:  “com.revature.controller”, “com.revature.driver”.
 
As a general rule of thumb, try not to exceed triple nesting.
