## Job story

Me as an lonely, retired elderly want t meet people for love, company or make some new friends because I have a lot of time but just a very few people to spend it with. 

There are a lot of elderly people who are capable of walking, cycling and many other activities. But they barely go outside only because they are alone. "Old Love" can help those people, we can connect a lot of people together to create a world where older people date even more then younger people. Lets help the lonely, retired elderly.


***

## Styleguide

![](https://github.com/sreen020/ProfileringTECH/blob/master/wikiImages/styleguide.png)


***

## Design login page

Not every old person is as good with handling the modern technique. Therefor we chose to add primary functions only. We want to make this as easy as possible for the users. Because a lot of older people don't have a smartphone we disabled the location functions so that you won't have any disabilities when using a computer.

![](https://github.com/sreen020/ProfileringTECH/blob/master/wikiImages/login.png)


***

## Design home page

As explained is the text above we also keep it simple on the home screen. The main objective is to scroll trough all the people and if you want to select a specific option you can filter and sort them after clicking the "filter" button.

![](https://github.com/sreen020/ProfileringTECH/blob/master/wikiImages/home.jpg)

## Requirements List

I have divided my job story. In my requirements list you will find a list with them. Using this list I will have a good overview of my project and my progress.

- User will see a responsive webpage.

- User can login
- User can logout
- User can register

- User can filter using age
- User can filter using location
- User can sort using low to high age
- User can sort using high to low age
- User can sort using nearby to far away
- User can sort using far away to nearby

- User will see a list with filtered / sorted results

There are several NPM packages that would be able to help me accomplish realizing all these points above. I will show these packages in a MoSCoW-tabel.

## MoSCoW-methode

With the MoSCoW-methode you can prioritize the things you have to do. There are 4 categories:

**M - must haves: ** These demands are important and need to be in the project ASAP. <br>
**S - should haves:** These demands are desirable and could be very usefull for the project.<br>
**C - could haves:** These demands are nice to have and will be intergraded if there is time left.<br>
**W - won't haves:** These demands will not make the project for now. Maybe in the future or with a follow-up project.<br>

| Nodemon            | dev dependencies                                      | S |
|--------------------|-------------------------------------------------------|---|
| express            | Parses requests and show them as req.body             | M |
| body-parser        | parses cookies and puts the cookie information on req | M |
| cookie-parser      | web application framework                             | S |
| express-handlebars | templating language                                   | M |
| express-session    | Sessions for filtering, loggin, etc                   | M |
| mongodb            | for connection to the database                        | M |
