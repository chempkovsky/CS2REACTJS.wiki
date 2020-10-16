Under the tests of 'C0'-article we can see that **non navigation aware components** still available to any user. There are two **non navigation aware **
**components**: `lform`-component and `O2m`-component. Of course, `lform`-component can be replaced by `rdlist`-component. But what about `O2m`-component. 

The answer is pretty simple, put any **non navigation aware component** as a child for the Feature-component. 
- Any Feature component is a navigation aware.
  - It checks self against permission. If there is not permission to use this component, it shows error message and redirects to the home page.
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
        const permMask: number = this.context.getDashBrdMask('ManuscriptDFeatureFtrComponent');
        return ((permMask & 1) === 1) ;
    }
    componentDidMount() {
        ...
        if(!this.onPermMask()) {
            this.onNavError();
            return;
        }
       ...
    }
````
- Any Feature-component checks permission for each child
````javascript
     componentDidMount() {
        ...
        let perms: boolean[] = [
            !((this.context.getViewModelMask('LitManuscriptView') & 1) === 1),
            !((this.context.getViewModelMask('LitManuscriptView') & 1) === 1),
            !((this.context.getViewModelMask('LitManuscriptView') & 1) === 1),
        ];
        this.setState({ perms: perms });
        ...
    }
````
and in the render method it hides any child that has not permission to be shown
````javascript
         ....
                    <div  hidden={ (this.state.colSpan[0][0] === 0) || this.state.perms[0] }
                          style={{ gridColumnEnd: `span ${this.state.colSpan[0][0]}`, gridRowEnd: `span ${this.state.rowSpan[0][0]}` }}>
                        <Suspense fallback={<div>Loading...</div>}>
                         <LitManuscriptViewLformComponent
                            contMenuItems={ this.state.contMenuItems[0] }
                            onContMenuItem={this.onContMenuItem}
                            maxHeight={ this.state.maxHeight[0][0] }
                            filterMaxHeight={ this.state.filterMaxHeight[0][0] }
                            showAddFltItem={true} showFilter={true}
                            caption='Title for LitManuscriptView' 
                            canAdd={true} canUpdate={true} canDelete={true} 
                          />
                        </Suspense>
                    </div>
                    <div  hidden={ (this.state.colSpan[1][0] === 0) || this.state.perms[1] }
                          style={{ gridColumnEnd: `span ${this.state.colSpan[1][0]}`, gridRowEnd: `span ${this.state.rowSpan[1][0]}` }}>
                          <Route  render={(props) => <Suspense fallback={<div>Loading...</div>}><LitManuscriptViewRdroutingComponent {...props} 
                                contMenuItems={ this.state.contMenuItems[1] }
                                onContMenuItem={this.onContMenuItem}
                                maxHeight={ this.state.maxHeight[1][0] }
                                filterMaxHeight={ this.state.filterMaxHeight[1][0] }
                                showAddFltItem={true} showFilter={true} showBackBtn={true}
                                canAdd={true} canUpdate={true} canDelete={true} 
                          /></Suspense>}/> 
                    </div>
         ....

````