### Instructions
- open `src\shared\components\app-glbl-login\app-glbl-login.tsx`-file
- find `doSubmit()`-method

````scharp
    doSubmit() {
        if(! this.checkValid() ) return;
        AppGlblLoginService.login(this.context, this.username.Value, this.password.Value)
        .then((res: any) => res.json())
        .then(
            (respdata: any ) => {
                this.context.UserName = this.username.Value;
                this.context.setAuthInfo(respdata);
/*
                AspnetusermaskViewService.getcurrusermasks(this.context)
                .then((res: any) => res.json())
                .then(
                    (respdata: any ) => {
                        this.context.perms = AspnetusermaskViewService.src2array(respdata);
                    },
                    (error: any) => {
                        this.context.showError('http', error);
                    }
                );
*/
                this.onCancel()
            },
            (error: any) => {
                this.context.showError('http', error);
            }
        );
    }
````

- uncomment fragment of the code
````javascript
    doSubmit() {
        if(! this.checkValid() ) return;
        AppGlblLoginService.login(this.context, this.username.Value, this.password.Value)
        .then((res: any) => res.json())
        .then(
            (respdata: any ) => {
                this.context.UserName = this.username.Value;
                this.context.setAuthInfo(respdata);

                AspnetusermaskViewService.getcurrusermasks(this.context)
                .then((res: any) => res.json())
                .then(
                    (respdata: any ) => {
                        this.context.perms = AspnetusermaskViewService.src2array(respdata);
                        this.onCancel(); //  this line must be added
                    },
                    (error: any) => {
                        this.context.showError('http', error);
                    }
                );

               // this.onCancel() this line must be commented
            },
            (error: any) => {
                this.context.showError('http', error);
            }
        );
    }
````
- Put mouse cursor on the `AspnetusermaskViewService`-word and click 'Quick Fix...'

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0C0s01.png)

- Click 'import default AspnetusermaskViewService ...'

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0C0s02.png)

- Save the file.

- open `src\shared\services\app-glbl-settings.service.tsx`-file
  - find `getViewModelMask()`-method and comment `return 15;`-line

````javascript
    getViewModelMask(vwModel: string): number {
      // return 15; // delete this line when vwModels is ready
      let pk = this.vwModels[vwModel];
      if(typeof pk === 'undefined') return 0;
      let rid: number = Math.floor(pk/7);
      if(rid >= (this.perms.length-3))  return 0; 
      let sft: number = (pk - rid * 7) * 4;
      let rslt = this.perms[rid];
      if(sft > 0) {
        rslt = this.perms[rid] >> sft;
      }
      return rslt; 
    }
````
- open `src\shared\services\app-glbl-settings.service.tsx`-file
  - find `getDashBrdMask()`-method and comment `return 1;`-line

````javascript
    getDashBrdMask(dshBrd: string): number {
      // return 1; // delete this line when dshBrds is ready
      let pk = this.dshBrds[dshBrd];
      if(typeof pk === 'undefined') return 0;
      let rid: number = Math.floor(pk/31);
      if(rid >= (this.perms.length-14))  return 0; 
      let sft: number = (pk - rid * 31);
      let rslt = (this.perms[rid+14])
      if(sft > 0) {
        rslt = (this.perms[rid+14]) >> sft;
      }
      return rslt; 
    }
````
- open `src\shared\services\app-glbl-settings.service.tsx`-file
  - make sure that `vwModels` and `dshBrds` are correctly defined and their Ids are the same as in the database.
    - for instance in our case `vwModels` and `dshBrds` are as below
````javascript
    public perms: number[] = [0,0,0,0,  0,0,0,0,  0,0,0,0,  0,0,0,0,  0,0,0,0];
    public vwModels:  { [key: string]: number } = {
        'LitGenreView': 0,
        'LitEditionView': 1,
        'LitCountryView': 2,
        'LitLanguageView': 3,
        'LitDialectView': 4,
        'LitPublisherView': 5,
        'LitAuthorView': 6,
        'LitManuscriptView': 7,
        'LitBookView': 8,
        'aspnetdashboardView': 9,
        'aspnetmodelView': 10,
        'aspnetroleView': 11,
        'aspnetrolemaskView': 12,
        'aspnetuserView': 13,
        'aspnetusermaskView': 14,
        'aspnetuserrolesView': 15,
    };
    public dshBrds:  { [key: string]: number } = {
        'ManuscriptRFeatureFtrComponent': 0,
        'ManuscriptDFeatureFtrComponent': 1,
        'AdminUsersFtrComponent': 2,
        'AdminRolesFtrComponent': 3,
    };
````
- save `src\shared\services\app-glbl-settings.service.tsx`-file

- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start

### Tests
- Or make sure you are in SignOut-state
- Try to navigate to 'rrouting', 'drouting', 'dfeature' and 'rfeature'
  - only error messages will be shown

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0C0s03.png)

- SignIn as `guest@gmail.com`

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0C0s04.png)

- navigate to 'rrouting'
  - Open context menu
    - `Modify` and `Delete` items are unavailable (according to GuestRole definition)
    - Navigate to `Book` is available (according to GuestRole definition)

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0C0s05.png)


