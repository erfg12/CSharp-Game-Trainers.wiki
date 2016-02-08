If you're using Visual Studios 2015 you can make your program always run with administrative privileges.

Edit your app.manifest file and change the lines below:

`<requestedExecutionLevel level="asInvoker" uiAccess="false"/>`

to

`<requestedExecutionLevel level="requireAdministrator" uiAccess="false" />`

If you get a ClickOnce error when trying to compile:

Right click on project, select properties > Security tab > "Enable ClickOnce security settings". Uncheck this.