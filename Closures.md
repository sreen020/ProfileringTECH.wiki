A closure always have functions, they are called the inner function and the outer function. This inner function always have acces to the functions declared in the parent function (outer function). 

`const url = ‘test-url’`<br>
<br>
`Function outerFunction(url) {`<br>
   `fetch(url).then(() => {`<br>
	`console.log(url)`<br>
   `})`<br>
`}`<br>

When you have a function defined inside an other function like the fetch is this example. Then this function has access to the variables and scope of the outer function even if the outer function is done executing and those variables are no longer accessible outside that function

Web Dev Simplified. (2019, 3 december). Learn Closures In 7 Minutes. Geraadpleegd van https://www.youtube.com/watch?v=3a0I8ICR1Vg
