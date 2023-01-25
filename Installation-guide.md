UbikAuhenticator was created to be quite polyvalent. As a consequence, some configuration must be done.

# First installation

***TODO*** faire un fichier pour le faire automatiquement

UbikAuthenticator will **require** `dotnet 6.0` and the following packages:
```bash
# 1) Install Dotnet on an DEBIAN machine.
#    For more infos, go to Microsoft's website https://learn.microsoft.com/en-us/dotnet/core/install/linux-debian
#    Remember, we want the SDK 6.0 !
wget https://packages.microsoft.com/config/debian/11/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
sudo apt-get update && sudo apt-get install -y aspnetcore-runtime-6.0

# 2) Install the project, get lib and compile
# ASP.Net
dotnet add package Swashbuckle.AspNetCore
# SQLite
dotnet add package System.Data.SQLite.Core
# Redis
dotnet add package StackExchange.Redis
```
# Configuration

Once everything has been installed, let's configure some runtime environment. As an ASP.NET projects, parameters are added inside the [launchSettings.json](https://github.com/jamailun/UbikAuthenticator/blob/main/Properties/launchSettings.json) file.

Here is a table containing all parameters:

| Parameter name | Effect | Expected values |
|--|--|--|
| `ASPNETCORE_ENVIRONMENT`| ASP variable. Use "Production". | `{"Development", "Production"}` |
| `SECRET_KEY`| The common secret all game-servers will share. They will need it to register. | __ |
| `SALT`| The salt used in password hashes. | __ |
| `EMAIL_REGEX`| The regex used to validate emails. | _A regex string_ |
| `IAUTH`| The mode of account database system to use. | `{"redis", "sqlite", "fake"}` |
| `IAUTH.sqlite.path`|**SQLITE:** the path to the storage file. | _A local file path,_ `/var/ubikauth/storage.db` _for example_ |
| `UAITH.redis.endpoints`| **REDIS:** A list of Redis endpoints. Separated by semi-colons. | _A string with the form_ `redis-endpoint-1:1234;redis-endpoint-2:1234`  |
| `UAITH.redis.password`| **REDIS:** The password to use in the authentication process | __ |
| `UAITH.redis.user`| **REDIS:** The username to use in the authentication process | __ |


### Additional notes:
- The `fake` mode will store account data in the RAM and is transcient. To use for testing purposes only.
- If you have only on Redis endpoint, don't put any `;` in the list.
- UbikAuthenticator will persist all keys on Redis, but be careful about it's configuration;
