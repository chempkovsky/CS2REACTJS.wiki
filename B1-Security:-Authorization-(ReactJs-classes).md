### Note 1:
In "A7 Security: Authorization (ViewModels)"-article It was described of how to import ViewModel definition. Not only the ViewModels definitions were imported, but also the Web Api service definitions, UI List Properties and UI Form Properties. Thus, there is no need to make any customizations before generating the code. The only thing to do is make sure that there were no errors during the import operation.

Instructions:
- Run Viisual Studion 2019
- Open the “ReactDmLit” solution, which is located in the folder:
  - C:\Development\Demo\ReactDmLit
- Right click `src`-folder of ReactJs-project ('PREPARATION STEPS AFTER CREATING PROJECTS'-paragraph of '04'-article)
  - Open Javascripts Wizard
  - click next button on the first page
- On the second page 
  - select aspnetchckdbcontext - DBcontext
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0B1s01.png)

- On the third page 
  - select any item except `==Context==`. For instance, select **aspnetdashboardView**.
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0B1s02.png)

- On the fourth page 
  - click 'Batch processing'-button
  - Batch Actions dialog will shown

![DB structure](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0B1s03.png)


- In 'Batch Actions' dialog
  - select 14230-AspNetAllBatch.json for Material UI project
  - select 14230-AspNetAllBatch.fluent.json for Fluent UI project
  - click 'Start'-button
  
Close 'Batch Actions' dialog and close Javascripts Wizard.

![DB structure](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0B1s04.png)

All security classes are ready to use.