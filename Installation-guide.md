UbikAuhenticator was created to be quite polyvalent. As a consequence, some configuration must be done.

# First installation

UbikAuthenticator is meant to be use with a container. That said, you can just use dotnet CLI. Here's how you can install it:
```bash
# Get the repo
git clone https://github.com/jamailun/UbikAuthenticator.git
cd UbikAuthenticator

# 1) You can use Docker. ONCE you've configured the environment, you can build and deplay with:
# Build the image
docker build -t ubik-authenticator -t Dockerfile .
# Run the docker and expose the ports. the '-it' is for debugging, you can remove it in production. Here we also override a variable _(please don't do like that)_
docker run -it -p 5000:80 -p 5001:443 -e "SECRET.admin=superPassword" ubik-authenticator

# 2) With screen and dotnet:
screen -d -m dotnet run
```
# Configuration

Once everything has been installed, let's configure some runtime environment. This project use a simplified properties format in the file [env.properties](https://github.com/jamailun/UbikAuthenticator/blob/main/env.properties) file.

Here is a table containing all parameters:

| Parameter name | Effect | Expected values |
|--|--|--|
| `SECRET.admin`| The super secret, use for admin operations. | __ |
| `SECRET.server`| The secret required for game servers, for registering and for account's token validation. | __ |
| `SALT`| The salt used in password hashes. | __ |
| `EMAIL_REGEX`| The regex used to validate emails. | _A regex string_ |
| `STORE`| The mode of account database system to use. | `{"redis", "sqlite", "fake"}` |
| `STORE.sqlite.path`|**SQLITE:** the path to the storage file. | _A local file path,_ `/var/ubikauth/storage.db` _for example_ |
| `STORE.redis.endpoints`| **REDIS:** A list of Redis endpoints. Separated by semi-colons. | _A string with the form_ `redis-endpoint-1:1234;redis-endpoint-2:1234`  |
| `STORE.redis.password`| **REDIS:** The password to use in the authentication process | __ |
| `STORE.redis.user`| **REDIS:** The username to use in the authentication process | __ |


### Additional notes:
- The `fake` mode will store account data in the RAM and is transcient. To use for testing purposes only.
- UbikAuthenticator will persist all keys on Redis, but be careful about it's configuration.

# Account data structure

As UbikAuthenticator handles account data by itself, it can be useful to store additional elements directly within. All storage and registration will vary accordingly to the structure definition. UbikAuthenticator has been created with customization in mind.

## Modifing the account structure

The file managing this structure is also `env.properties`, with the format"`STRUCT.account.<FIELD>=<VALUE>`"

Here is a realist example:
```properties
STRUCT.account.username=@USERNAME
STRUCT.account.password=@PASSWORD
STRUCT.account.email=email REQUIRED UNIQUE
STRUCT.account.firstname=string
STRUCT.account.lastname=string
STRUCT.account.birthdate=date REQUIRED
STRUCT.account.mmr=float
```

### Syntax explanations

This file must only contain `KEY=VALUE` elements, empty lines or commented lines. Two values are reserved and must be present: `@USERNAME` and `@PASSWORD`. Note that the name of the corresponding key can vary to correspond to your expectations.
Any non-reserved value must be written as `<TYPE> [UNIQUE] [REQUIRED]` _(don't worry, 'unique' and 'required' can be interchanged)_.
- `TYPE` describes the stored datatype. All allowed types will be listed after this paragraph.
- `UNIQUE` means that one value can only exist once in all databases. For example here, you won't be able to share the same mail address between two accounts.
- `REQUIRED` means that the field is not optional during registration or data update.

### Allowed types

| Type name | Details |
|--|--|
| `string` | A simple string, without any size limit. |
| `email` | An email string. The validator's regex is modifiable. Limit of 64 characters. |
| `integer` | An integer numeric value. |
| `float` | An floating point numeric value. |
| `boolean` | An integer value. |
| `json` | Raw JSON. Must be syntaxically correct. |
| `date` | A date, with the SQL format `yyyy-MM-dd` |

**Note** if you are using the SQLite storage, be careful with migrations !