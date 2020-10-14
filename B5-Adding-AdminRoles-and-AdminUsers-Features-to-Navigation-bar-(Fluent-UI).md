- Open "App.tsx"-file
- Add following JSX-fragment
```html
                            <Route path="/admin/users" render={(props) => 
                               <AdminUsersFtrComponent  {...props}/>
                            } /> 
                            <Route path="/admin/roles" render={(props) => 
                               <AdminRolesFtrComponent  {...props}/>
                            } /> 

```
- into `<Switch>` of the `<Route>`

- Add following JSX-fragment:
```html
          {
            name: 'admin',
            collapseByDefault: true,
            links: [
                  {
                    name: 'users',
                    url: '/admin/users',
                    key: '/admin/users',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
                  {
                    name: 'roles',
                    url: '/admin/roles',
                    key: '/admin/roles',
                    icon:'LocationDot',
                    isExpanded: false,
                    disabled: false,
                  },
            ]
          },
```
- into definition of the `groups`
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

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0B5s01.png)

### AdminUsers

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0B5s02.png)
