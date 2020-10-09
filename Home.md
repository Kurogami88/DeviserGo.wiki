# DeviserGo

A framework with flexibility in mind, yet contain the core features required for any backend developers to quickly create prototypes without the need to rewrite all the common features required by all projects.

### System Design

> ![System Architecture](https://github.com/Kurogami88/DeviserGo/blob/master/img/ProjectArchitecture.png?raw=true)

- The projects are generated in modules, and with the correct configurations, you can easily create microservice architecture with DeviserGo.

### Creating your Database

> ![Database Config](https://github.com/Kurogami88/DeviserGo/blob/master/img/ExcelDBConf.png?raw=true)

- Setup your database credential so that DeviserGo can create the appropriate connections

> ![Database Config](https://github.com/Kurogami88/DeviserGo/blob/master/img/ExcelDBTable.png?raw=true)

- Each of the excel sheet apart from `config` represents a table in your database.  
Modify them according to your requirements, but if you wish to utilize the incorporated `Login`/`Token`/`ACL`/`Audit` features, do not remove the existing configurations given to you in `database.xlsx`.

- Setting your length and default
```
Length - X or X,Y
16 for INT(16)/VARCHAR(16)
64,2 for DECIMAL(64,2)
```
```
Default - X or FUNC()
XXXX or CURRENT_TIMESTAMP()
```

### Creating your API

> ![Database Config](https://github.com/Kurogami88/DeviserGo/blob/master/img/ExcelApi.png?raw=true)

- Setting your generated project credentials

### Generating your Golang Project Code

> ![Database Config](https://github.com/Kurogami88/DeviserGo/blob/master/img/GeneratorConf.png?raw=true)

- Modify `deviser.conf` and ensure the path to your `database.xlsx` and `api.xlsx` is correct

1. Run DB Generator
```
Run dbGenerator.exe
Check output.log (if you didn't change deviser.conf) for details
```

2. Run API Generator
```
Run apiGenerator.exe
Check output.log (if you didn't change deviser.conf) for details
```

3. Open your newly generated Golang project
```
Open out/{Project}
Run go test or go run {Project}
```

4. Open the .env file and modify some keys (especially JWT_KEY and JWT_EXPIRY_MIN)

5. Most files are completed for you except all the {version}{API Name} e.g. `v1AccessLog`  
Modify the individual operation file with the proper logic.  
Calling `result.DoResponse(w)` will end and return the response to the HTTP call.

### Standard functions generated for you

- **AuthEncryptPassword**  
The password stored in the database must be encrypted, as you create your API to register an account, please use this function to encrypt the password before you store it into the database
- **{var DeviserResponse}.DoResponse**  
This function ends the API operation and returns the result of the API to the caller
- **LogDebug / LogInfo / LogWarning / LogError**  
Logging function that logs if your log level in your .env is lower or equal to the log function. E.g. LOG_LEVEL=INFO, will log only info/warning/error logs
- **DB{Table}Create / DB{Table}RetrieveUnscopeCondition / DB{Table}RetrieveCondition / DB{Table}Retrieve / DB{Table}Update / DB{Table}UpdateCondition / DB{Table}Delete / DB{Table}DeleteUnscope / DB{Table}DeleteUnscopeCondition**  
The framework uses [gorm.io](https://gorm.io/docs/index.html) for database operation. Generally, it will update and delete based on the primary key in the given struct
- **SendSMTPMail** (if smtp is enabled)  
Send an email via the SMTP server and email set in your .env file

### Standard API generated for you

Apart from the API you specified, these API are also generated for you

- **/alive**  
Check if server is operational
- **/login** (if login is enabled)
- **/logout** (if login is enabled)
- **/purge** (if login is enabled)  
Purge all expired token, if users did not logout themselves

### Adding ACL for your roles

Enabling ACL for your API requires you to add permissions for the respective roles into the ACL table  
Type is fixed as 'API' for your API. You may add more types if you need more specific ACL such as database ACL or individual database column ACL

Currently, ACL does not work well with routes with params in their URL, e.g. **/account/1**  
Please use **/account?id=1** or adding the params as a json in the request body if you wish to enable ACL
```
Insert role = '{role name}', type = 'API', key = '/{API path}'  
e.g. INSERT Acl (`role`,`type`,`key`) VALUES ('admin', 'API', '/v1/accessLog')
```