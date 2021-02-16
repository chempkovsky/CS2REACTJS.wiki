Security has two aspects: Authentication and Authorization

### Authentication
**Authentication implemented using OAuth 2.0 Bearer Token Usage.**
Executing 00000-ContextLevelBatch.json (or 00000-ContextLevelBatch.fluentui.json) generates a basic ready to use implementation of such authentication.
Please consult 12,13,14 and 15 articles to clarify how to use "ContextLevelBatch"-script.

- Authentication consists of:
  - `src\shared\services\app-glbl-login.service.jsx` to call backend Web Api services
  - `src\shared\services\app-glbl-settings.service.tsx` to hold **Bearer Token** which is returned after login. (It's `AuthInfo`-property and `UserName`-property)
  - `src\shared\services\app-glbl-settings.service.tsx` to define http headers for other requests to backend services. (It's `getAuthInfoHeader()`-method)
  - `src\shared\components\app-glbl-chngpswd`-page to change password
  - `src\shared\components\app-glbl-login`-page to login
  - `src\shared\components\app-glbl-logout`-page to logout
  - `src\shared\components\app-glbl-register`-page to register
  - `src\App.tsx' application component which has global menu item

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A4s01.png)

### Important "persistence" note:
As it was mentioned above `src\shared\services\app-glbl-settings.service.tsx`-service holds **Bearer Token** in a local variable **which is not persistent**!!!

````javasccript 
    protected authInfo: any = null;
    public getAuthInfo(): any {
        return this.authInfo;
    };
    public setAuthInfo(info: any): void {
        if(typeof info === 'undefined') {
            this.authInfo = null;
        } else {
            this.authInfo = info;
        }
    }
    protected userName: string|null = null;
    public get UserName(): string|null {
        return this.userName;
    }
    public set UserName(val: string|null) {
        if(val)
            this.userName = val;
        else 
            this.userName = null;
        if(this.userMethod) this.userMethod(this.userName ? this.userName : '');
    }
````
So after reloading any page using the browser the **Bearer Token** will be lost.

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A4s02.png)

There is no secure standard of how to persist important information on the client side (we mean session, local storage and so on). The developer should decide how to implement such a persistence.

### Bearer Token usage note:
`src\shared\services\app-glbl-settings.service.tsx`-service is available to any generated component. For instance:

````javasccript
export default class LitGenreViewEformComponent extends Component<ILitGenreViewEformPropsInterface, ILitGenreViewEformStateInterface> {
    static contextType = AppGlblSettingsContext;
````
On the other hand, every method that makes a Web Api call refers to `src\shared\services\app-glbl-settings.service.tsx`-service as well. For Instance:
````javasccript
    public static getall(appGlblSettings: IAppGlblHttpHlpInterface): Promise<Response> {...}
    public static getwithfilter(appGlblSettings: IAppGlblHttpHlpInterface, filter?: ILitAuthorViewFilter | null): Promise<Response> {...}
    public static getone(appGlblSettings: IAppGlblHttpHlpInterface , authorId: number ): Promise<Response> {...}
    ...
````

`src\shared\services\app-glbl-settings.service.tsx` service is used to get URL and to prepare http headers. If **Bearer Token** is available it will be added to the header. For instance:
````javasccript
        let serviceUrl: string = appGlblSettings.getWebApiPrefix('LitAuthorView') + 'litauthorviewwebapi';   
        let headers: {[k: string]: any} =  appGlblSettings.getAuthInfoHeader();
````