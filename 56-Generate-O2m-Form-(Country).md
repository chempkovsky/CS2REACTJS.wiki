### For the Country we have Dialect which is a detail entity. 
O2m-form (one-to-many form) is a master-detail.

- To generate O2m-form for Country View
    - Run Visual Studio and Open “DmLit” solution
    - Right Click
        - src/components/lit-country-view
    - And select “Add/JavaScript Wizard” menu item to open the Wizard dialog

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki056s01.png)

- Note:
    - On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/img1004.png)

    - Click “Next”-button

- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/img1005.png)

`<LitCountryViewO2mComponent/>`-component will be generated

    - Click “Next”-button

- On the third page of the dialog the developer should select the View. Select:
    - “LitCountryView“.
    - Click "Next"-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki056s02.png)

- On the fourth page of the dialog the developer should click "Batch Processing"-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki056s03.png)

“Batch actions” dialog will be shown.
    - Select “01700-O2m.json” or “01700-O2m.fluent.json”
    - Click “Start”-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki056s04.png)


