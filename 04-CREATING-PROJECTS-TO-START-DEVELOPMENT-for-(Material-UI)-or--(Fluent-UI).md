## Any web application has two main parts:
- Client side
- Server side
- This presentation explains how to create projects **for the client and server sides**.
- Let's start by organizing folders:
- **Suppose**, the root folder name for all projects will be

   `C:\Development\Demo`

### Client side: Create a reactjs project named "LitAppMatetial" to use the Material UI library.
- Step #1
  - Run Windows command prompt cmd.exe
- Step #2
  - enter command:
    - cd c:\Development\Demo
- Step #3
  - To create the project enter the command:
    - npx create-react-app LitAppMatetial --template typescript
- Step #4
  - enter command
    - cd LitAppMatetial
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


### Client side: Create a reactjs project named "LitAppFluent" to use the Microsoft Fluent UI library.
- Step #1
  - Run Windows command prompt cmd.exe
- Step #2
  - enter command:
    - cd c:\Development\Demo
- Step #3
  - To create the project enter the command:
    - npx create-react-app LitAppFluent --template typescript
- Step #4
  - enter command
    - cd LitAppFluent
