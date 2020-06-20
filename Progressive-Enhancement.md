**What is Progressive Enhancement?** <br>
The key reason to use Progressive Enhancement is to build a stable and strong basis of your application. the core features will be written using PE, after these are stable you can move on to the more complex features.  

With Progressive Enhancement (PE) you divid your application in several layers. The first layer is the HTML. This sounds standard but the meaning of PE is that every functionality works on every layer. So if there is a person who can't load the javascript and css, the application still has to work. So on the first layer we use html forms to send http requests. These requests will be handled in the back-end. 

On the second layer we add the css. Here you can make the design and have little interactions (dropdown, checkbox hack, etc). 

On the third layer you will have the... Javascript. Here you can make the whole app work nicely and smooth. Some things you wrote earlier on the back-end you can now write it in the front end for a better experience. 

Keeping this in mind, the way of writing and thinking about code in the beginning of a project is really different than usual. 



**Progressive enhancement in our project**<br>
While making our app we continuously thought about progressive enhancement. At first we needed to make our own feature work without any css and Javascript (plain HTML). When this is working we can continue to the next step, make the feature work without Javascript. At this point you'll see a big difference when it comes to design. But the working behind this all is this the same HTML form request. 

You see the three images below. These show how the feature looks for each layer. This is a feature to update set and update someones preferences. 

**Feature without CSS and Javascript:**<br>
![](https://github.com/sreen020/ProfileringTECH/blob/master/wikiImages/pe-1.png)

**Feature without Javascript:**<br><br>
![](https://github.com/sreen020/ProfileringTECH/blob/master/wikiImages/pe-2.png)


**Final feature (HTML, CSS & Javascript):**<br><br>
![](https://github.com/sreen020/ProfileringTECH/blob/master/wikiImages/pe-3.png)
