###                                       Welcome to UraniumJS Wiki pages 

# Getting started....

UJS is build on Node Package Manger, First you have to install NPM in your local.Go to Node Package Manager official website and install.

Go to Github page and clone repository into your local folder.Let's call it project folders.UJS has inbuilt command line interface or you can use yours own local terminal.

run following command
```
npm install -g

``` 

**Note**

_make sure to install npm module globally for use ujs custom command, or you can use ```npm install``` and make sure to run ```npm link``` after ```npm install``` execute to install all needed packages._

UJS has three main folders. Pages, routes and component,Pages handle all the virtual pages in the your project.Routes handle all the routes.all the component you create in project is inside the component folder.this one allow you to reuse component.

In the first time you have to run
```ujs init```
command.This one create all the folder structure and routes.js template files inside your project root.

UJS using browserify to bundle the project automatically when you change the project source.

To run auto bundle you have to run
```ujs start```
every time when you doing development.The bundle files is save in dist directory in root.

# Create your first project

You have now newly created UJS project.Lets create your first page.All the pages should create in pages folder.lets create new ts file call homePage.ts .create HomePage class inside ts file.

```
export class homePage {

}

```

In UJS all the pages represent by class.so we can use every type script feature inside the project.

Now you have to put this page in route files.routes files tell UJS which class should run in which path.

You need to put HomePage class run in first it all routes it mean ```/```

So you need to put it in like this,

```export class routes extends Routers {

    constructor() {

        super({

            '/': HomePage,
            '/second': SecondPage /** This line for only understanding no need to add */ 

        });

    }

}```

Make sure to import HomePage into routes.js files.

Now your class will run on the ```'/'``` url path (https://url_path/) but nothing show because you have not render component inside the page class.

# Creating component

Creating component is some what different from other framework you used.
In UJS there are not html tags for creating html view, there is only object called Element.you have to call this Element object and pass the view values.

create class name with component, lets call it mycomponent
```export class mycomponent {

}
```
make sure to import Element from UJS core...

```import {Element} from '../../src/lib_modules/_uraniumview/element```

now create your first div element inside the class.

Element is and object, you can assign it as public variable.the component element (now its baseElement) always should be public to get it from pages classes.

```
  public baseElement: Element = new Element({
         'element': 'div'
     },this);
```
you can see the _this_ keyword pass to Element object.This is very important. this keyword represent current class object.make sure to pass you class scope into created element.

you can put any stranded html inline attributes and their value into this object.

```  
 public child: Element = new Element({
         'element': 'div',
         'class': 'child-first',
         'innerHTML': '11'
     },this);

```

you can use typescript feature to change element assign variable modifier type as private. in normally we use private modifier if we use this element only inside the class.if you wish to reuse element in your all component its good way to create separate class for public element.
there is special attribute called _element_, this attribute pass the type of the element to uraniunJS core view.
you can add any stranded html element like `<button>` `<div>` `<p>`

_UJS support every element that modern html support_

now we create two html div tag in here child and baseElement now we need to put that child element inside the baseElement.To do this UJS have glue method.Every element have glue method to take there children.

```this.baseElement.glue(this.child);```

not only one you can put any number of children inside there parent as html tag do.this can be done inside the constructer or custom method.

```
 this.baseElement.glue(this.child1);
 this.baseElement.glue(this.child2);
```
the last component class should be like this

```
export class mycomponent {

    public baseElement: Element = new Element({
         'element': 'div'
     },this);

    private child1: Element = new Element({
         'element': 'div',
         'class': 'child-first',
         'innerHTML': 'child1 inner html '
     },this);

    private child2: Element = new Element({
         'element': 'div',
         'class': 'child-second',
         'innerHTML': 'child2 inner html'
     },this);

   constructer() {
     this.baseElement.glue(this.child1);
     this.baseElement.glue(this.child2);
   }
}

```

Now you created your first component, now we need to add this into pages that you need.
all business logic of component is created inside the component class,

Go to pages folder and import your component into it

```
import {mycomponent} from '../component';

export class homePage {

}

```

create class base element inside the page class, this is not mandatory design ,you can even pass component into UJS Render method its naturally bind it into root in index.html, but its get more overhead to render more component inside one class.make sure to render only one Element inside the class for performance.

```
import {mycomponent} from '../component';
import {Element} from '../../src/lib_modules/_uraniumview/element

export class homePage {
  private classBaseElement = new Element({
         'element': 'div'
     },this);
}
```


## decorateHeader method _(deprecated this name will change another to meaning full name or to constructer method, issue is opened in github)_

decorateHeader method is the first method call by UJS core after class constructer.

When router calling this  decorateHeader method automatically calling by UJS, so every glue or appending logic and rendering method should inside this method or link with it.

modify decorateHeader method to get component and bind it into classBaseElement

```
decorateHeader() {
  let private myComponent: Element = new mycomponent().baseElement;
  this.classBaseElement.glue(this.child1);
  
 }

```

Now we need to render this one into index.html page. this one is done by UJS render method.

Render method handle render html tags inside the index.html.it get all the attributes from object and convert it into html tags with unique id.

we put Render method inside the decorateHeader to run.

```
decorateHeader() {
  let private myComponent: Element = new mycomponent().baseElement;
  this.classBaseElement.glue(myComponent);
  Render(this.classBaseElement);
 }

```
Render method has two parameter, 
```
Render(child_render_element,parent_element);


```
this parent_element is optional parameter. if you did not provide it ujs will bind child_render_element into root div in index.html.

last page class should be like this.

```
import {mycomponent} from '../component';
import {Element} from '../../src/lib_modules/_uraniumview/element

export class homePage {
  private classBaseElement = new Element({
         'element': 'div'
     },this);


decorateHeader() {
  let private myComponent: Element = new mycomponent().baseElement;
  this.classBaseElement.glue(myComponent);
  Render(this.classBaseElement);
 }

}

```
you can create more component and call it any pages class and bind it into classes base element and create full page with header body and footer as you wish.

now we create pages, routes and component and render it. this is simple example to use UraniumJS.There is lot of things to you need to know, like how to use event listener and two way and one way data binding from each component.

its welcome to contact me if you have any trouble (chamara19911218@gmail.com)   
