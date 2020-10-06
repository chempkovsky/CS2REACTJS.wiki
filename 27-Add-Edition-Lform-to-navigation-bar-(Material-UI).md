- Open "App.tsx"-file
- Add following JSX-fragment
```html
                        <Route path="/edition/lform" render={(props) => 
                            <LitEditionViewLformComponent canAdd={true} canUpdate={true} canDelete={true} 
                              showFilter={true} showAddFltItem={true} maxHeight={15} filterMaxHeight={2}/>
                        }/>
```
  - into `<Switch>` of the `<Route>`
```html
            <Route>
                <Suspense fallback={<div>Loading...</div>}>
                    <Switch>
                      ...

                        <Route path="/edition/lform" render={(props) => 
                            <LitEditionViewLformComponent canAdd={true} canUpdate={true} canDelete={true} 
                              showFilter={true} showAddFltItem={true} maxHeight={15} filterMaxHeight={2}/>
                        }/>
                    </Switch>  
                </Suspense>
            </Route>
```
- Add following JSX-fragment:
```html
              <Divider />
              <ListItem button onClick={ ()=> this.onMenuItemClick('/edition/lform') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="edition (lform)" />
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
              <ListItem button onClick={ ()=> this.onMenuItemClick('/edition/lform') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="edition (lform)" />
              </ListItem>
        </List>
        <Divider />
      </div>
    );
```
- Add definition of `LitEditionViewLformComponent` 
```html
const  LitEditionViewLformComponent = lazy(() => import('./components/lit-edition-view/components/lform/lit-edition-view-lform.component'));
```
- **right after imports** of the App.jsx-file
```html
...
import { MenuItem, Menu, Snackbar } from '@material-ui/core';
import AppGlblSettingsContext from './shared/contexts/app-glbl-settings.context';

const  AppGlblHome = lazy(() => import('./shared/components/app-glbl-home/app-glbl-home'));
...
const  LitEditionViewLformComponent = lazy(() => import('./components/lit-edition-view/components/lform/lit-edition-view-lform.component'));
```

- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start
- The result is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki027s01.png)
