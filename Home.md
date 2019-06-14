###                                       Welcome to UraniumJS Wiki pages 

# Getting started....

UJS is build on Node Package Manger, First you have to install NPM in your local.Go to Node Package Manager official website and install.

Go to Github page and clone repository into your local folder.Let's call it project folders.UJS has inbuilt command line interface or you can use yours own local terminal.

Run 

`npm install` 

to install all needed packages.

UJS has three main folders. Pages, routes and component,Pages handle all the virtual pages in the your project.Routes handle all the routes.all the component you create in project is inside the component folder.this one allow you to reuse component.

In the first time you have to run
`ujs init`
command.This one create all the folder structure and routes.js template files inside your project root.

UJS using browserify to bundle the project automatically when you change the project source.

To run auto bundle you have to run
`ujs start`
every time when you doing development.The bundle files is save in dist directory in root.

# Create your first project

You have now newly created UJS project.Lets create your first page.All the pages should create in pages folder.lets create new ts file call homepage.ts .create HomePage class inside ts file.

In UJS all the pages represent by class.so we can use every type script feature inside the project.

Now you have to put this page in route files.routes files tell UJS which class should run in which path.

You need to put HomePage class run in first it all routes it mean `/`

So you need to put it in like this,

`export class routes extends Routers {`

    `constructor() {`

        `super({`

            `'/': HomePage,`
            `'/second': SecondPage /** This is line for only understanding no need to add */` 

        `});`

    `}`

`}`

Make sure to import HomePage into routes.js files.

Now your class will run on the '/' url path (https://url_path/) but nothing show because you have not render component inside the page class.

# Creating component
//todo




