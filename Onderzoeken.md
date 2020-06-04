## Code standards 

**Variable Names**
I will use camelCase or name-dash to identify names of variables and functions. All the names will be written in english language.

**Spaces**
When I write code I like to have spaces between operators, curly braces. 

Example <br>
`{{Dont}}`
`{{ Do }} `

`if(i<5){` <br>
   `console.log('Dont')` <br>
`}else{` <br>
   `console.log('Sjoerd getting mad')` <br>
`}` <br>

`if (i < 5) {` <br>
   `console.log('Do!')` <br>
`} else {` <br>
   `console.log('I like it!')` <br>
`}` <br>

**semicolon**
Since ES6, there is no need to write a semicolon at the end of a javascript sentence. For my own visibility I'll remain doing that;

**Templating language**
As templating language I use Handlebars. The mustache {{ syntax }} reminds me of an php framework my previous job works with: laravel.

## Code style (linters)
**What is a linter? **
A linter scans your code while you write it and will give you an error when you have a syntax fault written. Linters is important to reduce errors and improve the overall quality of your code. Using lint tools can help you accelerate development and reduce costs by finding errors earlier.

**How do linters work**
1. Write the code.
2. Compile it.
3. Analyze it with the linter.
4. Review the bugs identified by the tool.
5. Make changes to the code to resolve the bugs.
6. Link modules once the code is clean.
7. Analyze them with the linter.
8. Do manual code reviews.

**ESLint**
ESLint is the most popular JavaScript linter, a tool that analyzes code for errors, which can include stylistic errors but also coding errors that lead to bugs. I chose to use ESLint and install a linter inside of my code editor.

## Code editors
Ik heb voorafgaand meerdere code editors uitgetest om te zien welke voor mij het fijnste werkt.

1. Atom
2. PHPstorm
3. Visual studio code

PHPstorm vind ik een goed programma alleen zal ik zelf niet snel gebruiken. Wanneer je aan het werk bent met grote back-end projecten zal dit waarschijnlijk de beste optie zijn maar tot die tijd hou ik het liever bij een kleinschaligere, lightweight editor zoals VScode en Atom.

To be honest, i didn't really notice that much of a difference between the two lightweight editors (Atom & VS code). I do prefer Visual Studio Code because I like the interface and the intergraded terminal better. I also like that the settings screens are in JSON. The last thing what I like more about VS code then Atom is the plugin tab. It is easy to search, find and install your plugin, when using atom it is hard to find as beginner.
Fun fact: VS code is made by Microsoft, Atom is made by Github. Github is bought by Microsoft???

## Packages
The term "package" is used to describe code that's been made publicly available. A package can contain a single file or many files of code. Generally speaking, a package helps you to add some functionality to your application. I used NPM to install my packages

I will use a few packages. There could be a few more later on but these will be my fundemental packages. 
- Nodemon (dev dependencies)
- body-parser (Parses requests and show them as req.body)
- cookie-parser (parses cookies and puts the cookie information on req)
- express (web application framework)
- express-handlebars (templating language)
- express-session (Sessions for filtering, loggin, etc)
- mongodb (for connection to the database)



## Recourses 
Bellairs, R. (2019, 19 maart). What Is Lint Code? And Why Is Linting Important? Geraadpleegd van https://www.perforce.com/blog/qac/what-lint-code-and-why-linting-important#:%7E:text=Linting%20is%20the%20automated%20checking,for%20programmatic%20and%20stylistic%20errors.&text=A%20lint%20tool%20is%20a,for%20various%20programming%20languages%20today.

Rubino, G. (2018, 5 maart). Prettier vs ESLint: What’s The Difference? Geraadpleegd van https://www.futurehosting.com/blog/prettier-vs-eslint-whats-the-difference/

What are JavaScript packages and dependencies? (2020, 4 juni). Geraadpleegd op 4 juni 2020, van https://cleverbeagle.com/blog/articles/what-are-javascript-packages-and-dependencies
