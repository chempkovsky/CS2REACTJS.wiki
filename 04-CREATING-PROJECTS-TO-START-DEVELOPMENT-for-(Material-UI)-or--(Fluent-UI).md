## Any web application has two main parts:
- Client side
- Server side

This presentation explains how to create projects **for the client and server sides**.
- Let's start by organizing folders:
  - **Suppose**, the root folder name for all projects will be

     `C:\Development\Demo`

### Client side: Create a reactjs project named "litappmatetial" to use the Material UI library.
- Step #1
  - Run Windows command prompt cmd.exe
- Step #2
  - enter command:
    - cd c:\Development\Demo
- Step #3
  - To create the project enter the command:
    - npx create-react-app litappmatetial --template typescript
- Step #4
  - enter command
    - cd litappmatetial
- Step #5 According to https://material-ui.com/getting-started/installation/
    - enter command
      - npm install @material-ui/core
- Step #6 According to https://www.npmjs.com/package/@material-ui/lab
    - enter command
      - npm install @material-ui/lab
- Step #7 According to https://material-ui.com/components/typography/#roboto-font-cdn
    - In the section `<head>...</head>` of the file `public\index.html` insert the following  
      - `<!-- Fonts to support Material Design -->`
      - `<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto:300,400,500,700&display=swap" />`
- Step #8 According to https://material-ui.com/components/icons/#installation
    - In the section `<head>...</head>` of the file `public\index.html` insert the following  
      - `<!-- Icons to support Material Design -->`
      - `<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons" />`
- Step #9 According to https://reactrouter.com/web/guides/quick-start
    - enter two commands
      - npm install react-router-dom
      - npm install @types/react-router-dom --save
- Step #10 According to https://www.npmjs.com/package/react-number-format
    - enter command
      - npm install react-number-format --save
- Step #11 According to https://material-ui-pickers.dev/getting-started/installation
    - enter command
      - npm i @date-io/date-fns@1.x date-fns
- Step #12 According to https://material-ui-pickers.dev/getting-started/installation
    - enter command
      - npm i @material-ui/pickers


### Client side: Create a reactjs project named "litappfluent" to use the Microsoft Fluent UI library.
- Step #1
  - Run Windows command prompt cmd.exe
- Step #2
  - enter command:
    - cd c:\Development\Demo
- Step #3
  - To create the project enter the command:
    - npx create-react-app litappfluent --template typescript
- Step #4
  - enter command
    - cd litappfluent
- Step #5 According to https://developer.microsoft.com/en-us/fluentui#/get-started
  - enter command
    - npm install @fluentui/react
- Step #6 According to https://www.npmjs.com/package/react-number-format
  - enter command
    - npm install react-number-format --save
- Step #7 According to https://developer.microsoft.com/en-us/fluentui#/controls/web/card
  - enter command
    - npm install @uifabric/react-cards
- Step #8 According to https://reactrouter.com/web/guides/quick-start
    - enter two commands
      - npm install react-router-dom
      - npm install @types/react-router-dom --save
- Step #11 
    - enter two commands
      - npm i @date-io/date-fns@1.x date-fns

## Creating C# projects for the Server side.
- CS2Reactjs is solution level tool. So, let's create four projects, one for each type of object (**Only for cross-project demonstration**):
  - Dm01Entity for Entities Framework Entity classes
  - Dm02Context for Entities Framework DB Context Classes
  - Dm03Views for Views (or ViewModels)
  - Dm04WebApp for Web-Api services
#### Creating C# project for Entity classes (Server side).
- Dm01Entity for Entities Framework Entity classes:
  - Run Visual Studio
  - Click File/New/Project menu item
  - In the dialog select “**Class library (.Net Framework)**” and click “next”
  - Enter “Dm01Entity” for the Project name
  - Select “C:\Development\Demo\” for the location
  - Enter “ReactDmLit” for the solution name
  - Click “Create”
#### Creating C# project for Entity Framework Dbcontext classes (Server side).
- Dm02Context for Entity Framework dbcontext classes:
  - Run Visual Studio
  - Open “ReactDmLit” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Project”-menu item
  - In the dialog select “**Class library (.Net Framework)**” and click “next”
  - Enter “Dm02Context” for the Project name
  - Click “Create”
#### Creating C# project for Views(or ViewModels) classes (Server side).
- Dm03Views for for Views (or ViewModels) :
  - Run Visual Studio
  - Open “ReactDmLit” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Project”-menu item
  - In the dialog select “Class library (.Net Framework)” and click “next”
  - Enter “Dm03Views” for the Project name
  - Click “Create”
#### Creating C# projects for Web-Api services (Server side).
- Dm04WebApp for Web-Api services:
  - Run Visual Studio
  - Open “ReactDmLit” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Project”-menu item
  - In the dialog select “Asp.Net Web Application (.Net Framework)” and click “next”
  - Enter “Dm04WebApp” for the Project name
  - Click “Create”
  - On the “Create a New Asp.Net Web Application”-dialog
  - Select Web Api
  - Under “Authentication” click change and select
  - Individual user account
  - Click “Create”

## PREPARATION STEPS AFTER CREATING PROJECTS
- Step #1:
    - Run Visual Studio 2019
    - Open the “ReactDmLit” solution, which is located in the folder:
        - C:\Development\Demo\ReactDmLit
    - Remove "Class1.cs" from each project:
    - Dm01Entity
    - Dm02Context
    - Dm03Views
- Step #3:
    - Run Visual Studio 2019
    - Open the “ReactDmLit” solution, which is located in the folder:
        - C:\Development\Demo\ReactDmLit
    - Add “Literature” folder to each project:
        - Dm01Entity
        - Dm02Context
        - Dm03Views

- Step #4:
    - Open the “ReactDmLit” solution
    - Add reference to
        - System.ComponentModel.DataAnnotations
    - to each project:
        - Dm01Entity
        - Dm02Context
        - Dm03Views
- Step #5:
    - Open the “ReactDmLit” solution
    - For Dm02Context project add the following NuGet package:
        - EntityFramework
    - For Dm03Views project add the following NuGet package:
        - Newtonsoft.Json
    - For Dm04WebApp project add the following NuGet package:
        - Microsoft.AspNet.WebApi.Cors
- Step #6:
    - Open the “ReactDmLit” solution
    - In Dm04WebApp project open file:
        - App_Start\WebApiConfig.cs
        - Add “using”:
            - using System.Web.Http.Cors;
        - In the body of the “Register” method add:
            - `config.EnableCors(new EnableCorsAttribute("*", headers:"*", methods:"*"));`
    - In Dm04WebApp project open file:
        - Providers\ApplicationOAuthProvider.cs
        - In the body of the “GrantResourceOwnerCredentials” method add:
          - `context.OwinContext.Response.Headers.Add("Access-Control-Allow-Origin", new[] { "*" });`

- Step #7:
    - Open the “ReactDmLit” solution
    - In the solution explorer right click solution node add select “Add/Existing Web site” menu item
    - In the dialog select the folder:
        - C:\Development\Demo\LitAppMatetial\src
    - Note:
        - Do NOT select LitAppMatetial-folder:
            - C:\Development\Demo\LitAppMatetial
- Step #8:
    - Open the “ReactDmLit” solution
    - In the solution explorer right click solution node add select “Add/Existing Web site” menu item
    - In the dialog select the folder:
        - C:\Development\Demo\LitAppFluent\src
    - Note:
        - Do NOT select LitAppFluent-folder:
            - C:\Development\Demo\LitAppFluent

- Step #9:
    - It is highly recommended to install in your network or virtual environment the following software:
        - MSSQL 2019 Developer Edition (Free Server)
        - SQL Server Management Studio 18.5 (Free Studio)
