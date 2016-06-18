If it is your first approach with topshelf framework go to http://docs.topshelf-project.com/en/latest/overview/commandline.html You will find there basic info about topshelf API.

### Installation
To install FileWatcherService build solutions. Navigate into ConsoleFileWatcherService\bin\<Release|Debug> run windows command prompt and type: `FileWatcherService.exe install`. This command will install FileWatcherService  as normall windows service. To verify that service was installed run this command into windows command prompt `@powershell -NoProfile -ExecutionPolicy unrestricted -Command " Get-Service|where {$_.Name -eq 'FileWatcherService'}"`

### Uninstallation
To uninstall FileWatcherService. Navigate into ConsoleFileWatcherService\bin\<Release|Debug> run windows command prompt and type: `FileWatcherService.exe uninstall`

### Stop service
To stop FileWatcherService. Navigate into ConsoleFileWatcherService\bin\<Release|Debug> run windows command prompt and type: `FileWatcherService.exe stop`

### Start service
To start FileWatcherService. Navigate into ConsoleFileWatcherService\bin\<Release|Debug> run windows command prompt and type: `FileWatcherService.exe start`