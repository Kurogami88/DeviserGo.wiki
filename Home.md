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

### Generating your Golang Project Coode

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