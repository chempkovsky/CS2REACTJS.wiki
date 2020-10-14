- Open "App.tsx"-file
- Add following JSX-fragment
```html
                        <Route path="/admin/roles" render={(props) => 
                            <AdminRolesFtrComponent {...props}/>
                        }/>
                        <Route path="/admin/users" render={(props) => 
                            <AdminUsersFtrComponent {...props}/>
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
              <ListItem button onClick={ ()=> this.onMenuItemClick('/admin/roles') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="admin (roles)" />
              </ListItem>
              <ListItem button onClick={ ()=> this.onMenuItemClick('/admin/users') }>
                <ListItemIcon> <Icon fontSize="small">fiber_manual_record_sharp</Icon> </ListItemIcon> 
                <ListItemText primary="admin (users)" />
              </ListItem>
        </List>
        <Divider />
      </div>
    );
```
- into definition of the `drawer`

- Add definition of `AdminRolesFtrComponent` and `AdminUsersFtrComponent`
```html
const  AdminRolesFtrComponent = lazy(() => import('./features/admin-roles/admin-roles.ftr.component'));
const  AdminUsersFtrComponent = lazy(() => import('./features/admin-users/admin-users.ftr.component'));
```
- **right after imports** of the App.jsx-file

- with Visual Studio 2019 run backend app Dm04WebApp.csproj
- with Visual Studio Code Run frontend app 
  - open Terminal ("Terminal/New Terminal"-menu item)
  - in the terminal run the command
  - npm start
- The result is as below

### AdminRoles
![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0B4s01.png)

### AdminUsers
![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0B4s02.png)
