## Scope
The scope is when a piece of code is running, which variables have acces to it. 

`Var parentScope = 1;`<br>
<br>
`Function childScope() {`<br>
    `Var child = 2;`<br>
    `Console.log(parentScope)`<br>
`}`<br>
<br>
`childScope(child);`<br>
`Console.log(child);`<br>

In this example above you see two console.logs. the one within the “childScope” function can acces the parentScope variable. But the second log cannot acces the “child” var. 

This is because of scope. When a variable is declared in the parent scope, the child scope have acces to the the variable. When you turn this around it does not. So when a variable is declared in the child scope, the parent scope has no acces to that variable.


## Context
The object that is executing the current function. The “this” keyword can mean different things, that depends on the context.<br>

If there is no other function only a:<br>
<br>
`console.log(this)`<br>
<br>
Then this is the window object.<br>
<br>
If the function is part of an object (method) -> “this” reference to the object <br>
<br>
`Const example = {`<br>
	`name: “Sjoerd”`<br>
	`first() {`<br>
	    `console.log(this);`<br>
	`}`<br>
`};`<br>
<br>
`Example.second = function() {`<br>
	`console.log(this);`<br>
`};`<br>
<br>
`example.second();`<br>

## Closures

A closure always have functions, they are called the inner function and the outer function. This inner function always have acces to the functions declared in the parent function (outer function). 

`const url = ‘test-url’`<br>
<br>
`Function outerFunction(url) {`<br>
   `fetch(url).then(() => {`<br>
	`console.log(url)`<br>
   `})`<br>
`}`<br>

When you have a function defined inside an other function like the fetch is this example. Then this function has access to the variables and scope of the outer function even if the outer function is done executing and those variables are no longer accessible outside that function

## Hoisting

When javascript compiles al the code, the variables like: var or const will be placed to the top of the project or to the top of the global scope. This depends on which moment the variable is declared.

`Console.log(myName)`
`var myName = “Sjoerd”`

`Result: Undefined`


Like you see in the example above, the variables will be transferred to the top of the code when the Javascript is being compiled. The key thing to know is that the only thing that is being transferred is the declaration of the variable and not the values. Javascript reserved room / space for the values. That is the reason why the example above turnout undefined


## Recourses
codeSTACKr. (2019, 21 december). JavaScript this Keyword Explained In 3 Minutes. Geraadpleegd van https://www.youtube.com/watch?v=Pi3QC_fVaD0

Web Dev Simplified. (2019, 3 december). Learn Closures In 7 Minutes. Geraadpleegd van https://www.youtube.com/watch?v=3a0I8ICR1Vg

Sandhu, S. (2020, 5 juni). What is Hoisting in JavaScript? - JavaScript In Plain English. Geraadpleegd van https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1

LearnCode.academy. (2014, 24 juli). Javascript Scope Tutorial - What Makes Javascript Weird...and Awesome Pt 4. Geraadpleegd van https://www.youtube.com/watch?v=SBwoFkRjZvE
