- Open "App.tsx"-file
- Add following JSX-fragment
```html
                          <Route path="/country/O2m" render={(props) => 
                              <div className={this.state.up ? styles.routeChildUp :styles.routeChild} >  
                                <LitCountryViewO2mComponent
                                  maxHeight={ 7 }
                                  filterMaxHeight={ 2 }
                                  showAddFltItem={true} showFilter={true}
                                  caption='Title for LitCountryView' 
                                  canAdd={false} canUpdate={false} canDelete={false} 
                                  canDetailAdd={true} canDetailUpdate={true} canDetailDelete={true}
                                  showDetailAddFltItem={true} showDetailFilter={true}
                                  {...props}
                                />                              
                              </div>} /> 
```
  - into `<Switch>` of the `<Route>`
```html
    <Route>
       <Suspense fallback={<div>Loading...</div>}>
          <Switch>
           ...

                          <Route path="/country/O2m" render={(props) => 
                              <div className={this.state.up ? styles.routeChildUp :styles.routeChild} >  
                                <LitCountryViewO2mComponent
                                  maxHeight={ 7 }
                                  filterMaxHeight={ 2 }
                                  showAddFltItem={true} showFilter={true}
                                  caption='Title for LitCountryView' 
                                  canAdd={false} canUpdate={false} canDelete={false} 
                                  canDetailAdd={true} canDetailUpdate={true} canDetailDelete={true}
                                  showDetailAddFltItem={true} showDetailFilter={true}
                                  {...props}
                                />                              
                              </div>} /> 
          </Switch>  
       </Suspense>
    </Route>
```
- Add following JSX-fragment:
```html
          {
            name: 'country',
            collapseByDefault: true,
            links: [
                  {
                    name: 'lform',
                    url: '/country/lform',
                    key: '/country/lform',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
                  {
                    name: 'o2m',
                    url: '/country/o2m',
                    key: '/country/o2m',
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
            name: 'country',
            collapseByDefault: true,
            links: [
                  {
                    name: 'lform',
                    url: '/country/lform',
                    key: '/country/lform',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
                  {
                    name: 'o2m',
                    url: '/country/o2m',
                    key: '/country/o2m',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
            ]
          },          
      ]}
```
- Add definition of `LitCountryViewO2mComponent` 
```html
const  LitCountryViewO2mComponent = lazy(() => import('./components/lit-country-view/components/o2m/lit-country-view-o2m.component'));
```
- **right after imports** of the App.jsx-file
```html
...
import CurrFlexScreen from "./shared/fx-flex-funcs/curr-flex-screen";
import Toast from './shared/components/toast/toast';
...
const  AppGlblHome = lazy(() => import('./shared/components/app-glbl-home/app-glbl-home'));
...
const  LitCountryViewO2mComponent = lazy(() => import('./components/lit-country-view/components/o2m/lit-country-view-o2m.component'));
```

- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start
- The result is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki058s01.png)
