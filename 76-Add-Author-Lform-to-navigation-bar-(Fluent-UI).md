- Open "App.tsx"-file
- Add following JSX-fragment
```html
           <Route path="/author/lform" render={(props) => 
             <div className={this.state.up ? styles.routeChildUp :styles.routeChild} >  
               <LitAuthorViewLformComponent showAddFltItem showFilter canAdd canUpdate canDelete maxHeight={20} filterMaxHeight={2} {...props} />
             </div>} /> 
```
  - into `<Switch>` of the `<Route>`
```html
    <Route>
       <Suspense fallback={<div>Loading...</div>}>
          <Switch>
           ...

           <Route path="/author/lform" render={(props) => 
             <div className={this.state.up ? styles.routeChildUp :styles.routeChild} >  
                <LitAuthorViewLformComponent showAddFltItem showFilter canAdd canUpdate canDelete maxHeight={20} filterMaxHeight={2} {...props} />
             </div>} /> 
          </Switch>  
       </Suspense>
    </Route>
```
- Add following JSX-fragment:
```html
          {
            name: 'author',
            collapseByDefault: true,
            links: [
                  {
                    name: 'lform',
                    url: '/author/lform',
                    key: '/author/lform',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
            ]
          },
```
  - into definition of the `groups`:
```html
      groups={[
          {
            name: 'Home',
            collapseByDefault: true,
            links: [
              {
                name: 'Home',
                url: '/home',
                key: 'Home',
                icon:'HomeSolid',
                isExpanded: false,
                disabled: false,
              },
            ]
          },
          ...
          {
            name: 'author',
            collapseByDefault: true,
            links: [
                  {
                    name: 'lform',
                    url: '/author/lform',
                    key: '/author/lform',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
            ]
          },
      ]}
```
- Add definition of `LitAuthorViewLformComponent` 
```html
const  LitAuthorViewLformComponent = lazy(() => import('./components/lit-author-view/components/lform/lit-author-view-lform.component'));
```
- **right after imports** of the App.jsx-file
```html
...
import CurrFlexScreen from "./shared/fx-flex-funcs/curr-flex-screen";
import Toast from './shared/components/toast/toast';
...
const  AppGlblHome = lazy(() => import('./shared/components/app-glbl-home/app-glbl-home'));
...
const  LitAuthorViewLformComponent = lazy(() => import('./components/lit-author-view/components/lform/lit-author-view-lform.component'));
```

- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start
- The result is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki076s01.png)

- click "Search"-button.
- "Search"-dialog will be shown

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki076s02.png)
