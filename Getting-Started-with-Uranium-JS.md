Uranium Js is a tool that used to creates heavy webpages with a great performance. This guide will go through the all necessary modules with examples to create a web application. We assume you install the Uranium Js into your local environment successfully. if you not, do not worry follow the very easy step in How to Install page.you can find that page by clicking the Install button on top of the right side in the navigation bar.

Uranium Js is with RPC architecture. that means Routes Pages and Components. We will describe this architecture later. Before getting started to make sure uranium js is working properly as described in How to Install page.

Now its time to dive deep in Uranium Js...

For getting started open a new command-line interface and navigate to the Uranium Js project folder. you can use Command Prompt in Windows and bash terminal in UNIX like system. we assume that the navigate folder is Uranium Js. run ujs init command on this. this will return some information log on the command-line.

```ujs init```

information: ujs init command doing several things.it creates controllers, routes and pages folders inside the project folder for place business logic. This does command only runs the first time when user use uranium js.if what happen user accidentally run ujs init command after some time in developing? Nothing, ujs only create a new folder if the folder is not there.it will never replace with a new one. if the user needs to replace all three folders with new ones you need to run ujs init command with --force or -f flag.

``` ujs init -f ``` or ```ujs init --force ```

Uranium Js using browserify for the bundle all dependencies in the project and use gulp js to stream building system.For activate gulp with browserify run ujs start command

``` ujs start ```

this will run gulp js stream building and bundle all dependencies into dist folder. gulp js stream building system bundle update bundle.js file inside the dist folder automatically every time the user updates the project.






 