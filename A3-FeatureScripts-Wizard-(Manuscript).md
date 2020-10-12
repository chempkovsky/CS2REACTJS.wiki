With **FeatureSripts Wizard**, a developer can model and generate pages with one or more **child **tabular forms. But on such pages, only **one child form can support routing**!!!

Let's create a pair of Feature-components for the Manuscript-View
- Preparation Steps
  - create "src\features\" folder (for all feature components)
  - create "src\features\lit-manuscript-view" subfolder (for manuscript features)
- Right click "src\features\lit-manuscript-view" and run **FeatureSripts Wizard**
- On the first page the destination folder is shown
- click Next-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s01.png)

- On the second page 
  - select "LitDbContext"
- click Next-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s02.png)

- On the third page 
- click Add-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s03.png)

- In the dialog
  - enter "ManuscriptRFeature"
  - check three items for LitManuscriptView: 01600, 01940 and 01700
  - click Save-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s04.png)

- We are on the third page again
  - Select "ManuscriptRFeature"
  - Click "Next"-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s05.png)

- On the fourth page 
  - Select "30100-.ftr.component.css"
  - Click "Next"-button

- On the fifth page 
  - Select "ftr.component.css.t4" for Material UI or "ftr.component.fluent.css.t4" for Fluent UI
  - Click "Next"-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s06.png)

- On the sixth page 
  - Click "Save"-button
  - After Save click "Next"-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s07.png)


- We are on the third page again
  - Select "ManuscriptRFeature"
  - Click "Next"-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s05.png)

- On the fourth page 
  - Select "30100-.ftr.component.tsx"
  - Click "Next"-button

- On the fifth page 
  - Select "ftr.component.tsx.t4" for Material UI or "ftr.component.fluent.tsx.t4" for Fluent UI
  - Click "Next"-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s08.png)

- On the sixth page 
  - Click "Save"-button
  - After Save click "Cancel"-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s09.png)

### Repeating all the steps above create next feature
- name = "ManuscriptDFeature"
- items for LitManuscriptView: 01600, 02040 and 01700

### Adding ManuscriptDFeatureFtrComponent and ManuscriptRFeatureFtrComponent to Navigation bar (Fluent UI)
- Open "App.tsx"-file
- Add following JSX-fragment
```html
           <Route path="/book/dfeature" render={(props) => 
                <ManuscriptDFeatureFtrComponent {...props} />
             } /> 
           <Route path="/book/rfeature" render={(props) => 
                <ManuscriptRFeatureFtrComponent {...props} />
             } /> 
```
  - into `<Switch>` of the `<Route>`
- Add following JSX-fragment:
```html
          {
            name: 'manuscript',
            collapseByDefault: true,
            links: [
                  {
                    name: 'lform',
                    url: '/manuscript/lform',
                    key: '/manuscript/lform',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
                  {
                    name: 'rrouting',
                    url: '/manuscript/rrouting',
                    key: '/manuscript/rrouting',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
                  {
                    name: 'rdouting',
                    url: '/manuscript/rdouting',
                    key: '/manuscript/rdouting',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
                  {
                    name: 'rfeature',
                    url: '/manuscript/rfeature',
                    key: '/manuscript/rfeature',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
                  {
                    name: 'dfeature',
                    url: '/manuscript/dfeature',
                    key: '/manuscript/dfeature',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
            ]
          },
```
- into definition of the `groups`
- Add definition of `ManuscriptDFeatureFtrComponent` and `ManuscriptRFeatureFtrComponent`
```html
const  ManuscriptDFeatureFtrComponent = lazy(() => import('./features/lit-manuscript-view/manuscript-d-feature.ftr.component'));
const  ManuscriptRFeatureFtrComponent = lazy(() => import('./features/lit-manuscript-view/manuscript-r-feature.ftr.component'));
```
- **right after imports** of the App.jsx-file

- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start
- The result is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s10.png)

### Adding ManuscriptDFeatureFtrComponent and ManuscriptRFeatureFtrComponent to Navigation bar (Material UI)
- Open "App.tsx"-file
- Add following JSX-fragment
```html
                        <Route path="/manuscript/dfeature" render={(props) => 
                            <ManuscriptDFeatureFtrComponent {...props}/>
                        }/>
                        <Route path="/manuscript/rfeature" render={(props) => 
                            <ManuscriptRFeatureFtrComponent {...props}/>
                        }/>
```
- into `<Switch>` of the `<Route>`

- Add following JSX-fragment:
```html
    const drawer = (
      <div>
        <div className={classes.toolbar} />
        <Divider />
        <List dense>
              ...
              <Divider />
              <ListItem button onClick={ ()=> this.onMenuItemClick('/manuscript/lform') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="manuscript (lform)" />
              </ListItem>
              <ListItem button onClick={ ()=> this.onMenuItemClick('/manuscript/rfeature') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="manuscript (rfeature)" />
              </ListItem>
              <ListItem button onClick={ ()=> this.onMenuItemClick('/manuscript/dfeature') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="manuscript (dfeature)" />
              </ListItem>
        </List>
        <Divider />
      </div>
    );
```
- into definition of the `drawer`

- Add definition of `ManuscriptDFeatureFtrComponent` and `ManuscriptRFeatureFtrComponent`
```html
const  ManuscriptDFeatureFtrComponent = lazy(() => import('./features/lit-manuscript-view/manuscript-d-feature.ftr.component'));
const  ManuscriptRFeatureFtrComponent = lazy(() => import('./features/lit-manuscript-view/manuscript-r-feature.ftr.component'));
```
- **right after imports** of the App.jsx-file

- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start
- The result is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A3s11.png)
