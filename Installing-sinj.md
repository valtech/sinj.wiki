First up you need to clone the repository and build the solution. 

Into your Sitecore Content Authoring application you then need to:
* Add a reference to **sinj.dll**
* Add a reference to **clearscript.dll**
* Copy **Sinj.Web/PushHandler.ashx** to a know location within your solution. E.g. /sitecore/sinj/pushhandler.ashx
* Setup IP restrictions on the new pushhandler.ashx to only allow access from valid ips

Note, if you don't have split Content Delivery and Content Authoring environments make these same changes to your single application. It's key to remember the last step as this locks down Sinj to only valid users.

Your app is now ready to receive Sinj requests. 

**Configuring a deployment**

_See further down for examples of each file type._

A suggested Visual Studio structure you'd follow for a basic deployment would be:
- Project.Sinj
 - Common
   - ClearScript.dll
    - Sinj.CommandLine.exe (built from the sinj repo)
    - sc-items.js (sourced from sinj/scripts)
    - sc-media.js (sourced from sinj/scripts)
    - sc-templates.js (sourced from sinj/scripts)
 - Environments
    - LOCAL-Client.js
    - LOCAL-Server.js
    - ENV-Client.js (note, you'd have one per environment e.g. QA-Client.js, UAT-Client.js etc.)
    - ENV-Server.js (note, you'd have one per environment e.g. QA-Server.js, UAT-Server.js etc.)
 - Scripts
    - MyFirstDeploy
       - HelloWorld.js
       - deploy.bat
 - Deployer.ps1 (see <https://github.com/tcuk/sinj/wiki/Deployer.ps1> )

Any new feature would then get added into your scripts folder and deployed as required by running **deploy.bat**.

**Example files**

_/Environments/QA-Client.js_

`var endpoint = "http://qa-cms.####/sitecore/sinj/pushhandler.ashx";`

_/Environments/QA-Server.js_

`var databases = ["master", "web"];`

_/Scripts/MyFirstDeploy/HelloWorld.js_

```
for (var i = 0; i < databases.length; i++) {
    var database = databases[i];
    $sc.log("Running against database '" + database + "'");
    $sc.use(database);

    scUpdateSingleField("{BE251BF7-4F14-4F58-B2F9-68A37350FC83}", 'en', "FieldName", "FieldValue");
}
```

_/Scripts/MyFirstDeploy/HelloWorld.js_

```
powershell -File ../../Deploy.ps1
pause
```