First up you need to clone the repository and build the solution. 

Into your authoring environment you then need to:
* Add a reference to sinj.dll
* Add a reference to clearscript.dll
* Copy Sinj.Web/PushHandler.ashx to a know location within your solution. E.g. /sitecore/sinj/pushhandler.ashx
* Setup IP restrictions on the new pushhandler.ashx to only allow access from valid ips