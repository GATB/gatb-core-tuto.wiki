The client side of the GATB-Core Online Tutorial is actually made of:

* two 'html' pages: [index.html](https://github.com/GATB/gatb-core-tuto/blob/master/client/index.html) and [gatb-compiler.html](https://github.com/GATB/gatb-core-tuto/blob/master/client/gatb-compiler.html)
* a few set of JavaScript codes

'index.html' page is a JQuery/Bootstrap based template. It is responsible for displaying the list of available lessons for a particular trail ([Rookie](http://gatb-core.gforge.inria.fr/training/index.html?trail=Rookie), [Expert](http://gatb-core.gforge.inria.fr/training/index.html?trail=Expert), etc.). The actual list of available lessons is contained in [globals.js](https://github.com/GATB/gatb-core-tuto/blob/master/client/js/globals.js) source code.

When you click on the link of a particular lesson on the 'index.hml' page, the browser switches to [gatb-compiler.html](https://github.com/GATB/gatb-core-tuto/blob/master/client/gatb-compiler.html). Again, this is a JQuery/Bootstrap based template responsible for displaying the content of the lesson: a title, a description, a c++ code editor filled in with a snippet, etc. And again, the lesson data is stored in [globals.js](https://github.com/GATB/gatb-core-tuto/blob/master/client/js/globals.js) source code.

Using such a template-based architecture enables us to easily add new content (e.g. lessons) in a very straightforward way: we just have to edit [globals.js](https://github.com/GATB/gatb-core-tuto/blob/master/client/js/globals.js) with new JSON description of the lesson(s) to add.