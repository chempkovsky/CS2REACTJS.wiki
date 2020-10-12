According to the requirements formulated by "A1 Navigation aware components (requirements)"-article we must start with "Book".

### We describe all the steps for the Book. The same steps need to be done for the other Views.

- right click "\src\components\lit-book-view"-folder and run "JavaScript Wizard"
- On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.
- Click “Next”-button
- On the second page of the dialog the developer should select existing DbContext file. Select:
  - Dm02Context (project)
  - LitDbContext (context)
- Click “Next”-button
- On the third page of the dialog the developer should select the View. Select:
    - “LitBookView“. 

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A2s01.png)
- Click “Next”-button
- On the fourth page of the dialog click "Batch processing":

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A2s02.png)

- To generate Navigation aware components with "Add/Update/Delete"-form implemented as a navigation aware page the developer runs:
  - 01820-Redit.json ("Add/Update/Delete"-page) for Material UI or 01820-Redit.fluent.json for Fluent UI
  - 01920-Rlist.json (tabular page) for Material UI or 01920-Rlist.fluent.json for Fluent UI
  - 01940-Rrouting.json (navigation tree component) for Material UI or 01940-Rrouting.fluent.json for Fluent UI

- To generate Navigation aware components with "Add/Update/Delete"-form implemented as a dialog the developer runs:
  - 02020-Rdlist.json (tabular page) for Material UI or 02020-Rdlist.fluent.json for Fluent UI
  - 02040-Rdrouting.json (navigation tree component) for Material UI or 02040-Rdrouting.fluent.json for Fluent UI

Let's take a look at the "01940-Rrouting"-component. 

````html
export default class LitBookViewRroutingComponent extends Component<ILitBookViewRroutingPropsInterface> {
    static contextType = AppGlblSettingsContext;
    render () {
        let url = '/';
        if(this.props.match) {
            if(this.props.match.url) {
                url = this.props.match.url;
            }
        }
        if(url === '') url = '/';
        if(!url.endsWith('/')) url = url.concat('/');
        return(
            <Route>
              <Suspense fallback={<div>Loading...</div>}>
                 <Switch>
                   <Route path={`${url}LitBookView/:p2x0/:mode`} render={(props) => <LitBookViewReditComponent {...props}  
                                                        contMenuItems={this.props.contMenuItems} onContMenuItem={this.props.onContMenuItem}
                                                        caption='Modify(Delete) LitBookView' />} /> 
                   <Route path={`${url}LitBookView/:mode`} render={(props) => <LitBookViewReditComponent {...props}  
                                                        contMenuItems={this.props.contMenuItems} onContMenuItem={this.props.onContMenuItem}
                                                        caption='Add LitBookView' />} /> 
                    <Route path={`${url}LitBookView`} render={(props) => <LitBookViewRlistComponent {...props}  
                                                        maxHeight={this.props.maxHeight} filterMaxHeight={this.props.filterMaxHeight} 
                                                        caption='List of LitBookView' 
                                                        contMenuItems={this.props.contMenuItems} onContMenuItem={this.props.onContMenuItem}
                                                        showBackBtn={this.props.showBackBtn} showAddFltItem={this.props.showAddFltItem} showFilter={this.props.showFilter}
                                                        canAdd={this.props.canAdd} canUpdate={this.props.canUpdate} canDelete={this.props.canDelete} />} />
                    <Route exact path={`${url}`}>
                        <Redirect to={`${url}LitBookView`} /> 
                    </Route>
                </Switch>  
              </Suspense>
            </Route>
        );
    }
}
````
This is just a switch. But it declares all the navigation paths that are used by other navigation aware components.

### Adding LitBookViewRroutingComponent and LitBookViewRroutingComponent to Navigation bar (Material UI)
- Open "App.tsx"-file
- Add following JSX-fragment
```html
                        <Route path="/book/rrouting" render={(props) => 
                            <LitBookViewRroutingComponent canAdd={true} canUpdate={true} canDelete={true} 
                              showFilter={true} showAddFltItem={true} maxHeight={15} filterMaxHeight={2} {...props}/>
                        }/>
                        <Route path="/book/rdouting" render={(props) => 
                            <LitBookViewRdroutingComponent canAdd={true} canUpdate={true} canDelete={true} 
                              showFilter={true} showAddFltItem={true} maxHeight={15} filterMaxHeight={2} {...props}/>
                        }/>

```
  - into `<Switch>` of the `<Route>`
```html
            <Route>
                <Suspense fallback={<div>Loading...</div>}>
                    <Switch>
                      ...

                        <Route path="/book/rrouting" render={(props) => 
                            <LitBookViewRroutingComponent canAdd={true} canUpdate={true} canDelete={true} 
                              showFilter={true} showAddFltItem={true} maxHeight={15} filterMaxHeight={2} {...props}/>
                        }/>
                        <Route path="/book/rdouting" render={(props) => 
                            <LitBookViewRdroutingComponent canAdd={true} canUpdate={true} canDelete={true} 
                              showFilter={true} showAddFltItem={true} maxHeight={15} filterMaxHeight={2} {...props}/>
                        }/>
                    </Switch>  
                </Suspense>
            </Route>
```

- Add following JSX-fragment:
```html
              <Divider />
              <ListItem button onClick={ ()=> this.onMenuItemClick('/book/lform') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="book (lform)" />
              </ListItem>
              <ListItem button onClick={ ()=> this.onMenuItemClick('/book/rrouting') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="book (rrouting)" />
              </ListItem>
              <ListItem button onClick={ ()=> this.onMenuItemClick('/book/rdouting') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="book (rdouting)" />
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
              <ListItem button onClick={ ()=> this.onMenuItemClick('/book/lform') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="book (lform)" />
              </ListItem>
              <ListItem button onClick={ ()=> this.onMenuItemClick('/book/rrouting') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="book (rrouting)" />
              </ListItem>
              <ListItem button onClick={ ()=> this.onMenuItemClick('/book/rdouting') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="book (rdouting)" />
              </ListItem>
        </List>
        <Divider />
      </div>
    );
```
- Add definition of `LitBookViewRroutingComponent` and `LitBookViewRdroutingComponent`
```html
const  LitBookViewRroutingComponent = lazy(() => import('./components/lit-book-view/components/lit-book-view-rrouting.component'));
const  LitBookViewRdroutingComponent = lazy(() => import('./components/lit-book-view/components/lit-book-view-rdrouting.component'));
```
- **right after imports** of the App.jsx-file

- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start
- The result is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A2s03.png)

- The "Modify Item" form is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A2s04.png)

### Adding LitBookViewRroutingComponent and LitBookViewRroutingComponent to Navigation bar (Fluent UI)
- Open "App.tsx"-file
- Add following JSX-fragment
```html
           <Route path="/book/rrouting" render={(props) => 
             <div className={this.state.up ? styles.routeChildUp :styles.routeChild} >  
                <LitBookViewRroutingComponent showAddFltItem showFilter canAdd canUpdate canDelete maxHeight={20} filterMaxHeight={2} {...props} />
             </div>} /> 
           <Route path="/book/rdouting" render={(props) => 
             <div className={this.state.up ? styles.routeChildUp :styles.routeChild} >  
                <LitBookViewRdroutingComponen showAddFltItem showFilter canAdd canUpdate canDelete maxHeight={20} filterMaxHeight={2} {...props} />
             </div>} /> 
```
  - into `<Switch>` of the `<Route>`

- Add following JSX-fragment:
```html
          {
            name: 'book',
            collapseByDefault: true,
            links: [
                  {
                    name: 'lform',
                    url: '/book/lform',
                    key: '/book/lform',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
                  {
                    name: 'rrouting',
                    url: '/book/rrouting',
                    key: '/book/rrouting',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
                  {
                    name: 'rdouting',
                    url: '/book/rdouting',
                    key: '/book/rdouting',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
            ]
          },
```
- into definition of the `groups`
- Add definition of `LitBookViewRroutingComponent` and `LitBookViewRdroutingComponent`
```html
const  LitBookViewRroutingComponent = lazy(() => import('./components/lit-book-view/components/lit-book-view-rrouting.component'));
const  LitBookViewRdroutingComponent = lazy(() => import('./components/lit-book-view/components/lit-book-view-rdrouting.component'));
```
- **right after imports** of the App.jsx-file

- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start
- The result is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A2s05.png)

- The "Modify Item" form is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A2s06.png)

### Navigation aware components for Manuscript
After accomplishing all the steps above for Manuscript let's take a look at the LitManuscriptViewRroutingComponent. It includes paths for Book Views as well.

````html
export default class LitManuscriptViewRroutingComponent extends Component<ILitManuscriptViewRroutingPropsInterface> {
    static contextType = AppGlblSettingsContext;
    render () {
        let url = '/';
        if(this.props.match) {
            if(this.props.match.url) {
                url = this.props.match.url;
            }
        }
        if(url === '') url = '/';
        if(!url.endsWith('/')) url = url.concat('/');
        return(
            <Route>
              <Suspense fallback={<div>Loading...</div>}>
                 <Switch>
                   <Route path={`${url}LitManuscriptView/:depth/LitBookView/:p2x0/Manuscript/:p3x0/:mode`} render={(props) => <LitBookViewReditComponent {...props}  
                                                        contMenuItems={this.props.contMenuItems} onContMenuItem={this.props.onContMenuItem}
                                                        caption='Modify(Delete) LitBookView' />} /> 
                   <Route path={`${url}LitManuscriptView/:depth/LitBookView/:p2x0/Manuscript/:mode`} render={(props) => <LitBookViewReditComponent {...props}  
                                                        contMenuItems={this.props.contMenuItems} onContMenuItem={this.props.onContMenuItem}
                                                        caption='Add LitBookView' />} /> 
                    <Route path={`${url}LitManuscriptView/:depth/LitBookView/:p2x0/Manuscript`} render={(props) => <LitBookViewRlistComponent {...props}  
                                                        maxHeight={this.props.maxHeight} filterMaxHeight={this.props.filterMaxHeight} 
                                                        caption='List of LitBookView' 
                                                        contMenuItems={this.props.contMenuItems} onContMenuItem={this.props.onContMenuItem}
                                                        showBackBtn={this.props.showBackBtn} showAddFltItem={this.props.showAddFltItem} showFilter={this.props.showFilter}
                                                        canAdd={this.props.canAdd} canUpdate={this.props.canUpdate} canDelete={this.props.canDelete} />} />
                   <Route path={`${url}LitManuscriptView/:p2x0/:mode`} render={(props) => <LitManuscriptViewReditComponent {...props}  
                                                        contMenuItems={this.props.contMenuItems} onContMenuItem={this.props.onContMenuItem}
                                                        caption='Modify(Delete) LitManuscriptView' />} /> 
                   <Route path={`${url}LitManuscriptView/:mode`} render={(props) => <LitManuscriptViewReditComponent {...props}  
                                                        contMenuItems={this.props.contMenuItems} onContMenuItem={this.props.onContMenuItem}
                                                        caption='Add LitManuscriptView' />} /> 
                    <Route path={`${url}LitManuscriptView`} render={(props) => <LitManuscriptViewRlistComponent {...props}  
                                                        maxHeight={this.props.maxHeight} filterMaxHeight={this.props.filterMaxHeight} 
                                                        caption='List of LitManuscriptView' 
                                                        contMenuItems={this.props.contMenuItems} onContMenuItem={this.props.onContMenuItem}
                                                        showBackBtn={this.props.showBackBtn} showAddFltItem={this.props.showAddFltItem} showFilter={this.props.showFilter}
                                                        canAdd={this.props.canAdd} canUpdate={this.props.canUpdate} canDelete={this.props.canDelete} />} />
                    <Route exact path={`${url}`}>
                        <Redirect to={`${url}LitManuscriptView`} /> 
                    </Route>
                </Switch>  
              </Suspense>
            </Route>
        );
    }
}
````
- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start
- The result is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A2s07.png)

- The detail form is as below

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A2s08.png)