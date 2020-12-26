# What does Salal do?

Salal is a Python application that lets you write web pages using XML code like this:

```
<page>
  <event-listing>
    <event-name>The Battle of the Banjoes</event-name>
    <event-date year="2021" month="06" day="25"/>
    <event-location venue="Plucked Strings Club" address="291 S Grandview" city="Acme" state="WA" map="https://goo.gl/maps/WPR8SoK19yjGBSq1A"/>
    <event-price>$10 general admission, $8 students and seniors</event-price>
    <event-description>
      100 aspiring banjo stars duke it out in head-to-head contests to determine who wins this year's coveted Golden Banjo Award.
    </event-description>
    <ticket-link event_id="battle-of-the-banjoes">Buy Tickets</ticket-link>
  </event-listing>
</page>
```

Salal does this by creating an __abstraction layer__ over standard HTML, CSS, and JavaScript. There are a number of components to this abstraction layer, but the simplest and most commonly used is __templates__. Templates translate your custom XML code into standard HTML. Here is an example of 
what a template might look like for the `event-location` element in the example above:

```
<div class="event-list__event-location">
  <div class="event-listing__event-location--location">
    {{this.venue}}, {{this.address}}, {{this.city}}, {{this.state}}
  </div>
  <div class="event-listing__event-location--map">
    <a href={{this-map}}>Get Directions</a>
  </div>
</div>
```

A template consists of regular HTML plus __variable references__ - text that is surrounded by `{{` and `}}`. The XML file indicates what templates to use and provides values for each of the variables. The variable references get replaced by the appropriate values, and the result gets written out to a new file. This bit of magic is handled by [Jinja](https://palletsprojects.com/p/jinja/), a template engine that is also used by other web development tools such as the very popular [Flask](https://palletsprojects.com/p/flask/).

# Who is Salal intended for?

Although there are many web development tools out there, they tend to cluster into two main groups: Tools aimed at non-programmers, like [WordPress](https://wordpress.org/), and tools aimed at professional web developers, like [Angular](https://angular.io/). Salal is aimed people who like to code, and who aren't trying to avoid working with HTML and CSS, but who also don't want to deal with the learning curve for mastering a complicated new tool. If you are used to using [make](https://www.gnu.org/software/make/manual/html_node/Introduction.html) or [Maven](https://maven.apache.org/), Salal has a number of similarities to those tools.

To use Salal, you do need to be able to write HTML, CSS and (optionally) JavaScript. Salal just makes it easier to build a website in a way that is similar to how you would build a piece of software. In particular, it is set up in a way that supports common principles of code development, such as don't repeat yourself, separation of concerns, abstraction, and encapsulation. Although Salal is written in Python, no Python knowledge is necessary to use it, unless you want to use Python to create a backend for your site. 

# What kind of projects is Salal appropriate for?

Salal is most useful for websites...
* that are large enough that you don't want to have to keep repeating code page after page
* where most of the content is static (though if you're willing to set up a backend, you can certainly have dynamic content)
* either can do everything on the client side or requires a relatively basic backend


