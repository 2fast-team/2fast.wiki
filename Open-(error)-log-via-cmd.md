With the version 1.3.0+ it is possible to open the (error) log of the app at startup or during the app execution.

Command line parameters:
```
start twofastauth://config/set?startLogFileCmd=true
```

When the ```AppLog.log``` is created, the file is saved in the local folder:
```
%LOCALAPPDATA%\Packages\38343JanPhilippWeber.2fastTwoFactorAuthenticatorSu_nxr4mypqfqb9c\LocalState
```