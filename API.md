### CSharp
Method sends to caller list of all curentlly observed files.
```
public void GetObservedPaths()
{
    Clients.Caller.GetObservedPaths(_fileNotifierManager.PerformFileList());
}
```

Method remove form observable specyfic path.
```
public void RemoveObservedPath(string path)
{
    _fileNotifierManager.Remove(path);
}
```

Method add file or directory with filter and other attributes to list of observed files.
Structure is described by following JSON:
```
{ "directoryPath": "D:\test_directory", "filter": "*.*", "withSubDirectories": true}
```
```
public void AddFileToObserverPath(string json)
{
    var fileDto = JsonConvert.DeserializeObject<ObserveFileDto>(json);
    _fileNotifierManager.Set(fileDto);
}
```
### JavaScript
To create javascript client application I used _Microsoft.AspNet.SignalR.JS_ NugetPackage. 

