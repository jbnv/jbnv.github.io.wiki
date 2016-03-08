*Notes for the presentation to the Mandeville Web Developer Meetup on March 17, 2016.*

# What I Did

* Developed a demonstration application with Aurelia.
* Received a crash course in ES6.
* Dealt with a major issues with a concurrency.

# Aurelia: Overview

**[What is Aurelia?](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.1.4/doc/article/what-is-aurelia)** (In their own words.)

**[Getting Started](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.1.4/doc/article/getting-started)**

**[Cheat Sheet](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.1.4/doc/article/cheat-sheet)**

# The Demo Project: [Dummy Data](http://jbnv.github.io/dummydata/)

Generates a menu of generated data of several types for specific languages and countries.

Inspired by and adapted from my [first Chrome extension](https://github.com/jbnv/dummydata), which I wrote to quickly fill form fields during Web development.

Aurelia features demonstrated:
* Separation of concerns into components (navigation menu and content pane).
* Content binding with `${}` tags.
* Function binding with `click.trigger`.
* Conditional display with `if.bind`. 

Architecture: An `app` component that calls two other components, `menu` and `demo`. Aurelia components have an HTML file and a JavaScript file. [app.html](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/app.html) | [app.js](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/app.js) | [menu.html](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/menu.html) | [menu.js](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/menu.js) | [demo.html](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/demo.html) | [demo.js](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/demo.js)

# Other Takeaways

Learn a new technology by taking one of your existing works and applying the new technology to it.

Develop in increments. Do one thing at a time.

Commit each incremental change. The commit history you develop in the process is part of your documentation.
