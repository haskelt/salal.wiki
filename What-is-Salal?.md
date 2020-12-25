Salal is a system that makes it easier to build websites by creating an __abstraction layer__ over standard HTML, CSS, and JavaScript.

Now, in English: Standard HTML provides a variety of elements you can use in your web pages, like `section`, `h1`, `p`, and `input`. Each of these elements has a particular purpose, some default styling, and, for certain elements like `input`, some built-in functionality. However, for anything but the most basic website, you probably want to do things that the standard elements can't do. A good example would be an accordion, i.e., the ability to expand and collapse a particular chunk of content. There's no standard element for an accordion, however, you can get that functionality through a combination of HTML, CSS, and Javascript code. Once you've written that code, how do you make it easy to add accordions wherever you want them on a webpage?

There are many tools that try to solve that problem, and different tools take different approaches. The approach taken by Salal is inspired by how traditional programming languages work. Generally, when you have some code that you want to easily be able to use again and again, you will put it into a __function__ or __method__ or whatever your language calls that idea. Most languages have a variety of standard functions that are already available to you, like the standard HTML elements. You can extend those by writing your own custom functions, which can be used in exactly the same way as the standard functions. 

Historically, the HTML language hasn't provided any equivalent to custom functions that would allow you to create custom HTML elements. That is changing with the introduction of [Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components), but it isn't widely supported yet, and is also rather complicated to use


A function may optionally take __arguments__ or __parameters__ which allow you to customize how the code operates in different situations. 


 for building websites by filling generic __templates__ with __content__ that is specific to each page. It is written in Python, and is built on top of the popular [Jinja2](https://palletsprojects.com/p/jinja/) template engine. It is similar in spirit to [Lektor](https://www.getlektor.com/), another system that allows you to build websites from templates and content. Salal assumes knowledge of HTML and CSS, and is generally going to feel more comfortable to users who have some programming background. However, the system itself is designed to be very easy to use, keeping the focus on page content and design.

