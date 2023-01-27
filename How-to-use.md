# Server-side

Things to know for the game-server development. I will explain everything in a chronological order.

## Initialisation: server anknownledgment

In a first time, UbikAuthenticator will receive all registrations from your servers. Indeed, it' will be the job of UbikAuth to tell to clients where to connect: only the authenticator's endpoint has to be known from your services like website or launcher. That way if you change the server location it will be transparent for all those services.
Moreover, all servers will have to know the `SECRET.server` of UbikAuthenticator: if not any bad actor could pretend their machine is an official host !

### API requests

Then, all your servers will have to do this API request:
```json
{
  "method": "POST",
  "URI": "{{host}}/servers/register",
  "headers": {"Authorization": "{{SECRET.server}}"},
  "body": {
    "serverName": "_server_unique_identifier",
    "serverUrl": "123.123.123.123:1234"
  },
  "returns": "{{this_server_token}}"
}
```

## Player authentication

Now let's imagine that a player wants to log into their account. Throught the launcher (or anything really) you have to make the client call Ubik Authenticator with username, password and targeted server. Ubik Authenticator will check the authentication validity (user and password) in the accounts data storage (Redis or SQL). If the client authentication is legit, UbikAuth will return the player token and the server's adress.
Then, the client has to connect to server on the selected address by giving the token. The server will check the token's validity by sending a confirmation request to UbikAuthenticator, to then allow the connection.

### API requests

The register API call for creating a client
```json
{
  "method": "POST",
  "URI": "{{host}}/accounts/register",
  "body": {
    DEPENDS OF THE STRUCTURE
  },
  "returns": "{{this_server_token}}"
}
```
The login call. Please, note that 'username' and 'password' strings can vary according to the structure definition.
```json
{
  "method": "POST",
  "URI": "{{host}}/accounts/login/{{server_name}}",
  "body": {
    "username": "{{username}}",
    "password": "{{password}}",
  },
  "returns": "{{player_token}}"
}
```
Finally, for the server to check a player token's validity:
```json
{
  "method": "POST",
  "URI": "{{host}}/accounts/check/{{player_token}}",
  "headers": {"Authorization": "{{SECRET.server}}"},
  "returns": "{{player_uuid}}"
}
```
The server will then get the player's UUID in the confirmation response; UUID that can be use to fetch data from the game's database for example.

# Explanatory workflows

### Initial Workflow: servers registering

```mermaid
sequenceDiagram
participant S as Server
participant U as UbikAuthenticator
S ->> U  : /servers/register
U -->> S : server_token
```

### Active workflow : a client authenticates and connects to a server
```mermaid
sequenceDiagram
  participant C as Client
  participant U as UbikAuthenticator
  participant B as AccountDB
  participant S as Server

	C ->> U  : /players/login
	U ->> B  : Check if player exist
	B -->> U : 
	U -->> C : token + server address
	
  C ->> S  : authenticate(token)
  S ->> U  : /players/check (server_token,token)
	U -->> S : player_uuid
	S -->> C : Connection allowed
```
