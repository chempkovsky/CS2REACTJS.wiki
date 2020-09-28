## CS2REACTJS is a free and open source Rapid Application Development tool.
It's a tool for modeling and generating Web applications that are created with ReactJs Material UI or ReactJs Fluent UI or any other ReactJs UI library.
### It's implemented as Microsoft Visual Studio Extension (.vsix) and consists of five wizards:
1.  DBContext Wizard
1.  ModelViews Wizard
1.  WebApiServices Wizard
1.  JavaScripts Wizard
1.  FeatureScripts Wizard
### The development process cycle consists of the following steps:
* The developer starts with first entity which is C# Entity Framework class.
* Using **DBContext Wizard** generates new or modify existing Entity Framework DB-Context.
* Using **ModelViews Wizard** defines and generates Views which is subset of properties of current Entity and its masters
* Using **WebApiServices Wizard** defines and generates Web Api Services
* Using **JavaScripts Wizard** defines and generates rich client interface as typescript components
* Using **FeatureScripts Wizard** arranges generated components on the pages
* The developer adds next entity to the project and repeats all the steps above.

**Remark:**

  - The **DBContext**, **ModelViews** and **WebApiServices** wizards are used to generate the back end part of the application. These three wizards are C # class generators.
  - The **JavaScripts** and **FeatureScripts** wizards are used to create the front end part of the application. These two wizards generate Typescript classes, Typescript interfaces and css-files.

### Talking about "generator scripts":
* Generators are built on the basis of "T4 Text Template"-Microsoft technology.
* As a result, the developer can modify or rewrite any T4 script at any time.
* The latter makes **CS2Reactjs** an extremely flexible application development tool that speeds up the development process by several times.