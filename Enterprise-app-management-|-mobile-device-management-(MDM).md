With the version 1.3.0+ the app supports [Enterprise app management](https://learn.microsoft.com/en-us/windows/client-management/mdm/enterprisemodernappmanagement-csp) (Pro+ feature via subscription or one time purchase). 

Version | {PackageFamilyName}
--- | --- 
Beta | 38343JanPhilippWeber.2fastBeta_nxr4mypqfqb9c 
Live | 8343JanPhilippWeber.2fastTwoFactorAuthenticatorSu_nxr4mypqfqb9c

Several [variables](https://learn.microsoft.com/en-us/windows/client-management/mdm/enterprisemodernappmanagement-csp#userappmanagementappstorepackagefamilynameappsettingpolicysettingvalue) are available for configuration:

Key | Value
--- | --- 
Description |
Name | UseHiddenTOTP
Vaild values | true or false

OMA-URI
```
./User/Vendor/MSFT/EnterpriseModernAppManagement/AppManagement/AppStore/{PackageFamilyName}/AppSettingPolicy/UseHiddenTOTP
```


Key | Value
--- | --- 
Description |
Name | UseNTPServerCorrection
Vaild values | true or false

OMA-URI
```
./User/Vendor/MSFT/EnterpriseModernAppManagement/AppManagement/AppStore/{PackageFamilyName}/AppSettingPolicy/UseNTPServerCorrection
```

Key | Value
--- | --- 
Description |
Name | NTPServerString
Vaild values | NTP server url

OMA-URI
```
./User/Vendor/MSFT/EnterpriseModernAppManagement/AppManagement/AppStore/{PackageFamilyName}/AppSettingPolicy/NTPServerString
```

Key | Value
--- | --- 
Description |
Name | ActivateWindowsHello
Vaild values | true or false

OMA-URI
```
./User/Vendor/MSFT/EnterpriseModernAppManagement/AppManagement/AppStore/{PackageFamilyName}/AppSettingPolicy/ActivateWindowsHello
```


Key | Value
--- | --- 
Description |
Name | UseAutoLogout
Vaild values | true or false


OMA-URI
```
./User/Vendor/MSFT/EnterpriseModernAppManagement/AppManagement/AppStore/{PackageFamilyName}/AppSettingPolicy/UseAutoLogout
```

Key | Value
--- | --- 
Description |
Name | UseAutoLogout
Vaild values | 1 to 30

OMA-URI
```
./User/Vendor/MSFT/EnterpriseModernAppManagement/AppManagement/AppStore/{PackageFamilyName}/AppSettingPolicy/AutoLogoutMinutes
```