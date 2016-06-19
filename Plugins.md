### MEF plugins
If it is your first approach with MEF (Managed Extensibility Framework) go to: https://msdn.microsoft.com/en-us/library/dd460648(v=vs.100).aspx 

### IFileNotifier interface
```cs
public interface IFileNotifier
{
    void OnCreated(FileSystemEventArgs arg);
    void OnRename(RenamedEventArgs arg);
}
```
to create our own plugin add FileNotifier.dll as reference to your project. Your class has to implemented IFileNotifier interface. Moreover you have to add reference to System.ComponentModel.Composition and add Export attribute `[Export(typeof(IFileNotifier))]`.

### TextFileNotifierPlugin project presents how plugin should looks like.
```cs
[Export(typeof(IFileNotifier))]
public class TextFileNotifierPlugin : IFileNotifier
{
    private readonly string _fileName;

    public TextFileNotifierPlugin()
    {
        var dt = DateTime.Now;
        _fileName = @"E:\Notifierlog.txt";
    }

    public void OnCreated(FileSystemEventArgs arg)
    {
        SaveIntoFile(string.Format("[{0}]: {1}, {2}", DateTime.Now, arg.ChangeType, arg.FullPath));
    }

    public void OnRename(RenamedEventArgs arg)
    {
       SaveIntoFile(string.Format("[{0}]: {1} from {3} to {4}, {2}", DateTime.Now, arg.ChangeType, arg.FullPath, arg.OldName, arg.Name));
    }

    private void SaveIntoFile(string value)
    {
        using (var sw = new StreamWriter(_fileName, true))
        {
            sw.WriteLine(value);
        }
    }
}
```