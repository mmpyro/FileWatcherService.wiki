## C*#*
Method sends to caller list of all curentlly observed files.
```cs
public void GetObservedPaths()
{
    Clients.Caller.GetObservedPaths(_fileNotifierManager.PerformFileList());
}
```

Method remove form observable specyfic path.
```cs
public void RemoveObservedPath(string path)
{
    _fileNotifierManager.Remove(path);
}
```

Method add file or directory with filter and other attributes to list of observed files.
Structure is described by following JSON:
```javascript
{ "directoryPath": "D:\test_directory", "filter": "*.*", "withSubDirectories": true}
```
```cs
public void AddFileToObserverPath(string json)
{
    var fileDto = JsonConvert.DeserializeObject<ObserveFileDto>(json);
    _fileNotifierManager.Set(fileDto);
}
```

## JavaScript
To create javascript client application I used _Microsoft.AspNet.SignalR.JS_ NugetPackage.

```javascript
$.connection.hub.url = "http://localhost:8080/signalr";
notifier = $.connection.fileNotifierHub;
$.connection.hub.start();
```

###Add file to observed files
```javascript
var obj = { directoryPath: 'D:\test', filter: '*.*', withSubDirectories: true };
notifier.server.addFileToObserverPath(JSON.stringify(obj));
```

###Get list of observer paths
```javascript
notifier.server.getObservedPaths();
```

Create callback on client site
```javascript
notifier.client.getObservedPaths = function(data) {
   ...
}
```

###Remove file from observed paths
```javascript
notifier.server.removeObservedPath('D:\test');
```

###Monitoring actuall client connection state
```javascript
$.connection.hub.stateChanged(function (change) {
 if (change.newState === $.signalR.connectionState.reconnecting) {
      ...
 }
 else if (change.newState === $.signalR.connectionState.connected) {
      ...
 }
});
```

###Update when notification will come
```javascript
notifier.client.notify = function (message) {
   ...
};
```