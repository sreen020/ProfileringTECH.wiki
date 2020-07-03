## Scope
Scope is the area where variables can get accessed. There are three kind of scopes:
Global scope
Local scope
Lexical scope

**Global scope** <br>
The name speaks for itself, the value of a global scope can be accessed from everywhere. These variables are declared outside functions or statements. 

```
let global = “globalScope”

function example() {
	console.log(global);
};

```
outcome: globalScope

In the example above you can see that the global variable can be accessed within de function “example”. In this case we used let to declare a variable. What can we do with var?

```
if ( example == true ) {
	var a = “A”
	let b = “B”
}

Console.log(a)
Console.log(b)

// A
// Reference error: b is not defined
```
When using var, the variable can be accessed from within a statement into the global scope

**Local scope** <br>
When a variable is declared within a function, it can only be accessed from within the function. So not like the examples above.

```
function example() {
	var a = “A”
	let b = “B” 

	console.log(a)
	console.log(b)

	// A
	// B
}

console.log(a)
console.log(b)

// Reference error: a is not defined
// Reference error: b is not defined

```

You can see in this example that the first 2 console.logs are getting accessed. They are declared inside the function. The other 2 are not defined because the variable a and b have a local scope.


**Lexical scope** <br>
There are exceptions to the rule above… When you write a function in a function you deal with the lexical scope. So there are 2 functions, the outer function and the inner function. The inner function still have a local scope. But the outer function has acces to the inner function just like a global scope. But outside the outer function you can not have acces to the variables of the function. So this is called the lexical scope.

```
function outerFunction() {
	let exampleA = “lexical scope”

	function innerFunction() {
		let exampleB = “local scope”

		console.log(exampleA)
		console.log(exampleB)

		// lexical scope
		// local scope
	}
	
	console.log(exampleB)
	// Reference error: exampleB is not defined
}
```

## Closures <br>
A closure is a function having access to the parent scope, even after the parent function has closed. So basically when a function has finished executing those variables are still accessible. 

```
Function outerFunction() {
	var a = 2;
	var b = 3

	function innerFunction() {
		console.log(a + b)
	};
	setTimeout(innerFunction, 1000)
};

outerFunction();
```

So when the outerFunction(); is being called the outerFunction starts running. Because of the setTimeout the innerFunction starts 1 second later. The setTimout function callback to the innerFunction and still has acces to the parent scope. This means that when the innerFunction is starting, the outerFunction is done executing. 

Even if the outerFunction is done executing, the innerFunction is still able to have acces to the variables of the outerFunction.

## Context

In javascript you have a “this” property. The value of this can be refer to a variable in the same scope.

There are 2 types of context:
- creation phrase 
- Execution phase

**Creation phase** <br>
When the code is being called / executed for the first time it will make a global execution phase. When this is being called there are several stept happening.

A global object is created = Activation object is a special object in JS which contain all the variables, function arguments and inner functions declaration information
Creates the scope chain = initialize a list of all variables objects that are declared inside the current function
Determines the value of this = the JS engine initialize the value of this.

**Execution phase**<br>
In the execution phase javascript will scan through from top to bottom. The variables getting updaeted with the values and functions get executed. The javascript will look different after this phase:

The execution phase is running, every time a function is being executed. Unlike the creation phase, the execution phase will create an argument object which reference to all the parameters. After this, the parameters of this function are still undefined.

After this step the functions are being called one at the time in the execution context stack. When a function is called here, the parameters will receive their value. After this step the function is completely executed and the engine moves on to the next function.

## Hoisting
You may have heared that JavaScript places all variable and function declarations to the top when the JavaScript is being compiled. There is actually a lot more going on…

When a webpage is being loaded, space will be reserved for the values of variables and functions. Later on these empty variables will be filled. Not all code get hoisted, here some examples of code that does.

```
- let test;
- function testFunc() {
```

And here some examples of code that does not get hoisted:
```

- console.log(test)
- test = “This is a test”;
- testFunc();

```

The code you write will look different after hoisted. Before hoisting your code wille look like this:

```
Console.log(test);
Var test = “TestVar”;
```

After hoisting your code will look like this:

```
var test;
console.log(test);
test = “TestVar”;
```

When I was doing my research on Javascript I came across this example:

```
Const test = function() {
```

I didn’t understand what the reason for the const was, I thought maybe his own code standarts, maybe for readability. But turns out when u declare a function with a variable, that function will not get hoisted.

But how can we use hoisting? Because the declaration of the function/variable is being transferred to the top, you are able to call/invoke these functions before they are declared in your code.

```
testFunc();
secondTestFunc();

Function testFunc() {
	console.log(“this function is working”)
}

const secondTestFunc = function() {
	console.log(“This will return reference error”)
}
```

(function, var, let and const are hoisted in JavaScript, while the var declarations are initialized with undefined, but let and const declarations remain uninitialized.

This means you can’t access the variable before the value at the place it was declared in the code. This is what we call “Temporal Dead Zone”.

```
let a;
console.log(a); // outputs undefined
a = 1;
```
