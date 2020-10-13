Authorization can be characterized as role-based authorization with an extension that uses a bit mask vector. It means that the client side does not use the roles to define permissions for the given user. Instead, the client side receives a vector of permission bit masks. Right after login, the client side sends request for such a vector. For every ViewModel (ViewModel is in terms of current documentation) the client app requires four bits: Select bit, Add bit, Update bit and Delete bit. All bit groups are combined into bytes, then into words, and then into integers. The vector of integers is saved in the "perms"-variable of the `app-glbl-settings.service`-service.
````javascript
public perms: number[] = [0,0,0,0,  0,0,0,0,  0,0,0,0,  0,0, ...  0,0,0];
````
In addition, each ViewModel must be assigned a unique id
````javascript
    public vwModels:  { [key: string]: number } = {
        /*        
                'LitAuthorView': 0,
                'LitBookView': 1,
                'LitCountryView':2,
                'LitDialectView':3,
                'LitEditionView':4,
                'LitGenreView':5,
                'LitLanguageView':6,
                'LitManuscriptView':7,
                'LitPublisherView':8,
        */
    };
````
And the last thing, `app-glbl-settings.service`-service has a method that returns permission bitmask for the give ViewModel
````javascript
    getViewModelMask(vwModel: string): number {
      return 15; // delete this line when vwModels is ready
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
As it was mentioned in "A4"-article, all generated components have a reference on to `app-glbl-settings.service`-service. For instance:
````javascript
export default class LitBookViewLformComponent extends Component<ILitBookViewLformPropsInterface, ILitBookViewLformStateInterface> {
    static contextType = AppGlblSettingsContext;
````
lform component has `onPermMask() {...}`-method which is called by `componentDidMount()` and `componentDidUpdate()`
````javascript
    onPermMask() {
        const permMask: number = this.context.getViewModelMask('LitBookView');
        if(permMask !== this.state.permMask) {
            this.setState({ permMask: permMask });
            let crowMenuItems: Array<IWebServiceFilterMenuInterface> = [];
            if(this.props.rowMenuItems) crowMenuItems = this.props.rowMenuItems;
            let ctableMenuItems: Array<IWebServiceFilterMenuInterface> = [];
            if(this.props.tableMenuItems) ctableMenuItems = this.props.tableMenuItems;
            let canAdd = false;
            if(this.props.canAdd) canAdd = this.props.canAdd;
            let canUpdate = false;
            if(this.props.canUpdate) canUpdate = this.props.canUpdate;
            let canDelete = false;
            if(this.props.canDelete) canDelete = this.props.canDelete;
            this.setState({ rowMenuItems:
                [{id: 'update', caption: 'Modify Item', iconName: 'edit', iconColor: 'primary', enabled: (canUpdate && ((permMask & 4) === 4))},
                 {id: 'delete', caption: 'Delete Item', iconName: 'delete_forever', iconColor: 'secondary', enabled: (canDelete && ((permMask & 2) === 2))},
                 ...crowMenuItems] });
            this.setState({ tableMenuItems: 
                [{id: 'add', caption: 'Add Item', iconName: 'create', iconColor: 'primary', enabled: (canAdd && ((permMask & 8) === 8))},
                 ...ctableMenuItems] });
        }
    }
    componentDidMount() {
        this.onPermMask();
    }
    componentDidUpdate() {
        this.onPermMask();
    }
````

Navigation aware components have `onPermMask() {...}`-method as well. For instance, for "Add/Update/Delete"-form:
````javascript
    onNavError(): void {
        let msg = {
            message:'Incorrect Url.'
        };
        this.context.showError('Navigation Error', msg)
        if(this.props.history) {
            this.props.history.push("/");
        }
    }
    onPermMask() {
        const permMask: number = this.context.getViewModelMask('LitBookView');
        if(this.state.eformMode === EformMode.AddMode) {
            if (!((permMask & 8) === 8)) {
                return false;
            }
        } else if(this.state.eformMode === EformMode.UpdateMode) {
            if (!((permMask & 4) === 4)) {
                return false;
            }
        } else if(this.state.eformMode === EformMode.DeleteMode) {
            if (!((permMask & 2) === 2)) {
                return false;
            }}
        return true;
    }
...
    componentDidMount() {
        if(this.state.navErrorFlg) {
            this.onNavError();
            return;
        }
        if(!this.onPermMask()) {
            this.onNavError();
            return;
        }
        if(!this.state.postNavApplied) this.onPostNav();
    }
    componentDidUpdate() {
        if(this.state.navErrorFlg) {
            this.onNavError();
            return;
        }
        if(!this.onPermMask()) {
            this.onNavError();
            return;
        }
        if(!this.state.postNavApplied) this.onPostNav();
    }
````
In `componentDidUpdate()`-method or in `componentDidUpdate()`-method it checks for permission. If there is no permission it sends notification to the user and redirects to the "home" page: `this.props.history.push("/");`.

Talking about frontend, all is ready.

Talking about backend, the Web Api methods must be protected with [Role]-attributes.

### What part is not implemented yet?
We need a few Admin pages to assign roles to the user, to define permission bitmasks for each role. Of course, we need a small database to persist permission bitmasks. 

**All next "Authorization" articles will explain of how to generate such an Admin pages, small database and Web Api services.**

### Note:
"A3 FeatureScripts Wizard" article described modeling and code generation for the features. Feature objects require permission bitmasks as well. The difference is that the Feature only needs one permission bit. 

The "Authorization" code we are going to generate **includes Feature protection** as well.