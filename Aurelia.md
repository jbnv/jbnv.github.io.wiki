*Notes for discussion with the Mandeville Web Developer Meetup on March 17, 2016 and #FrontEndParty on April 28, 2016.*

Aurelia is a next-generation framework for single-page Web applications. 

# What I Did

* Developed a demonstration application with Aurelia.
* Converted another personal application into Aurelia.
* Received a crash course in ES6.

# Aurelia: Overview

**[What is Aurelia?](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.1.4/doc/article/what-is-aurelia)** (In their own words.)

**[Getting Started](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.1.4/doc/article/getting-started)**

**[Cheat Sheet](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.1.4/doc/article/cheat-sheet)**

Other resources: [Chatroom on Gitter](https://gitter.im/Aurelia/Discuss#) | [Stack Overflow](http://stackoverflow.com/questions/tagged/aurelia) | [Documents (Articles, API)](http://aurelia.io/docs.html#/api/home)

# The Demo Project: [Dummy Data](http://jbnv.github.io/dummydata/)

Generates a menu of generated data of several types for specific languages and countries.

Inspired by and adapted from my [first Chrome extension](https://github.com/jbnv/dummydata), which I wrote to quickly fill form fields during Web development.

Aurelia features demonstrated:
* Separation of concerns into components (navigation menu and content pane).
* Content binding with `${}` tags.
* Function binding with `click.trigger`.
* Iteration over collections with `repeat.for`.
* Conditional display with `if.bind`. 

Architecture: An `app` component that calls two other components, `menu` and `demo`. Aurelia components have an HTML file and a JavaScript file. [app.html](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/app.html) | [app.js](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/app.js) | [menu.html](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/menu.html) | [menu.js](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/menu.js) | [demo.html](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/demo.html) | [demo.js](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/demo.js) The menu and demo components share a [context](https://github.com/jbnv/jbnv.github.io/blob/master/dummydata/src/core/context.js).

# Song Charts

A personal project to record data about popular music, assign scores and create playlists. [Aurelia version](https://github.com/jbnv/SongChartAurelia)

# My Impressions on Aurelia

Nothing groundbreaking; can do everything with Angular, Knockout and other frameworks.

Code is much cleaner than Angular or Knockout.

If you like Durandal, you'll love Aurelia.

If you are already using Angular etc. in a project, keep using it. But if you are starting a new project and your expertise is JavaScript, consider Aurelia.

Very good for prototyping and rapid development. 

# Other Takeaways

Learn a new technology by taking one of your existing works and applying the new technology to it.

Develop in increments. Do one thing at a time.

Commit each incremental change. The commit history you develop in the process is part of your documentation.
