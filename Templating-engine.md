### 1. Pug (_First choice_)
![Pug Templating](https://cdn-images-1.medium.com/max/2600/1*wlnfryRcR5rNUzqgk6QMCw.png)

Pug was first known as jade and has been around for some time. 
In my opinion pug html looks a little cleaner and makes it more clear when you read back your code.
Pug uses a tabbing system 
It is quite similar to html but it doesn't use any <> tags so for example:
Regular html:
```
<html>
  <head>
    <title> My Title</title>
  </head>
  <body>
    <header>
      <nav>
        <a>My logo</a>
        <ul>
          <li><a>Home</a></li>
          <li><a>About</a></li>
        </ul>
      </nav>
    </header>
    <section>
      <p>
        Hello Testing
      </p>
    </section>
  </body>
</html>
```
Same code in Pug Html:
```
html
  head
    title  My Title
  body
    header
      nav
        a My logo
        ul
          li
            a Home
          li
            a About
    section
      p
        | Hello Testing
```
To add javascript in pug add an - tag in front of the javascript code.
Pug has a harder learning curve but once you get the hang of it, it will get easier.
At first i choose pug because the teacher gave us a live demo in pug so i used it as an example but now that i got used to it i'm glad i choose it.

[Pugjs.org](https://pugjs.org/)

To install Pug 
``` Npm install pug ```

### 2. Embedded javascript 
![Ejs Template](https://miro.medium.com/max/980/1*usicWavHRKy4Sjm2XTCBMA.jpeg)

Embedded Java script is one of the easier templating engines to learn.
It is quite similar to regular html which makes it easier to understand, to add javascript to a page all the user has to do is add tags like so <% Javascript code %>

Example code:
```
<html>
  <head><title><%= title %></title></head>
  <body>
    welcome <%= user%>;
  </body>
</html>
```

Ejs has a large community and is growing fast which means if you have an issue you can always ask on the forum for a fix.
Its also updated regularly with new functions and optimization of the templating engine.

[Ejs.co](https://ejs.co)

To install EJS
``` Npm install Ejs ```

### 3. Nunjucks
![Nunjucks logo](https://css-tricks.com/wp-content/uploads/2017/05/nunjucks.png)

Nunjucks was created by Mozilla who we all know from creating Firefox.
Its sort of similar to Ejs since it uses regular html and lets the user add javascript bij adding {% %} tags to the page.
Example code:
```
{% extends "base.html" %}

{% block header %}
<h1>{{ title }}</h1>
{% endblock %}

{% block content %}
<ul>
  {% for name, item in items %}
  <li>{{ name }}: {{ item }}</li>
  {% endfor %}
</ul>
{% endblock %}
```

Nunjucks mostly used by mozilla for their products but they are starting to get the engine more on the market.

[https://mozilla.github.io/nunjucks/](Nunjucks.io)

To install nunjucks
``` npm install nunjucks ```