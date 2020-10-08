- Open "App.tsx"-file
- Add following JSX-fragment
```html
                        <Route path="/country/o2m" render={(props) => 
                          <LitCountryViewO2mComponent
                              maxHeight={ 7 }
                              filterMaxHeight={ 2 }
                              showAddFltItem={true} showFilter={true}
                              caption='Title for LitCountryView' 
                              canAdd={false} canUpdate={false} canDelete={false} 
                              canDetailAdd={true} canDetailUpdate={true} canDetailDelete={true}
                              showDetailAddFltItem={true} showDetailFilter={true}
                            />                        
                          }/>
```
  - into `<Switch>` of the `<Route>`
```html
            <Route>
                <Suspense fallback={<div>Loading...</div>}>
                    <Switch>
                      ...

                        <Route path="/country/o2m" render={(props) => 
                          <LitCountryViewO2mComponent
                              maxHeight={ 7 }
                              filterMaxHeight={ 2 }
                              showAddFltItem={true} showFilter={true}
                              caption='Title for LitCountryView' 
                              canAdd={false} canUpdate={false} canDelete={false} 
                              canDetailAdd={true} canDetailUpdate={true} canDetailDelete={true}
                              showDetailAddFltItem={true} showDetailFilter={true}
                            />                        
                          }/>
                    </Switch>  
                </Suspense>
            </Route>
```
- Add following JSX-fragment:
```html
              <Divider />
              <ListItem button onClick={ ()=> this.onMenuItemClick('/country/lform') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="country (lform)" />
              </ListItem>
              <ListItem button onClick={ ()=> this.onMenuItemClick('/country/o2m') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="country (o2m)" />
              </ListItem>
```
  - into definition of the `drawer`:
```html
    const drawer = (
      <div>
        <div className={classes.toolbar} />
        <Divider />
        <List dense>
              ...
              <Divider />
              <ListItem button onClick={ ()=> this.onMenuItemClick('/country/lform') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="country (lform)" />
              </ListItem>
              <ListItem button onClick={ ()=> this.onMenuItemClick('/country/o2m') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="country (o2m)" />
              </ListItem>
        </List>
        <Divider />
      </div>
    );
```
- Add definition of `LitCountryViewO2mComponent` 
```html
const  LitCountryViewO2mComponent = lazy(() => import('./components/lit-country-view/components/o2m/lit-country-view-o2m.component'));
```
- **right after imports** of the App.jsx-file
```html
...
import { MenuItem, Menu, Snackbar } from '@material-ui/core';
import AppGlblSettingsContext from './shared/contexts/app-glbl-settings.context';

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

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki057s01.png)
