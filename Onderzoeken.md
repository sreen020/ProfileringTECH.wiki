## Code standards 

**Variable Names**
I will use camelCase or name-dash to identify names of variables and functions. All the names will be written in english language.

**Spaces**
When I write code I like to have spaces between operators, curly braces. 

Example
{{Dont}}
{{ Do }} 

if(i<5){
   console.log('Dont')
}else{
   console.log('Sjoerd getting mad')
}

if (i < 5) {
   console.log('Do!')
} else {
   console.log('I like it!')
}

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

## Recourses 
Bellairs, R. (2019, 19 maart). What Is Lint Code? And Why Is Linting Important? Geraadpleegd van https://www.perforce.com/blog/qac/what-lint-code-and-why-linting-important#:%7E:text=Linting%20is%20the%20automated%20checking,for%20programmatic%20and%20stylistic%20errors.&text=A%20lint%20tool%20is%20a,for%20various%20programming%20languages%20today.
