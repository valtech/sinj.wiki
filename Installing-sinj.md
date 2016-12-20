First up you need to clone the repository and build the solution. 

Into your Sitecore authoring application you then need to:
* Add a reference to sinj.dll
* Add a reference to clearscript.dll
* Copy Sinj.Web/PushHandler.ashx to a know location within your solution. E.g. /sitecore/sinj/pushhandler.ashx
* Setup IP restrictions on the new pushhandler.ashx to only allow access from valid ips

Note, if you don't have split Content Delivery and Content Authoring environments make these same changes to you application. It's key to remember the last step as this locks down Sinj to only valid users.