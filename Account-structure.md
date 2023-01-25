# Account data structure

As UbikAuthenticator handles account data by itself, it can be useful to store additional elements directly within. All storage and registration will vary accordingly to the structure definition.

# Modifing the account structure

The file managing this structure is [structures.json](https://github.com/jamailun/UbikAuthenticator/blob/main/Properties/structures.json).

For now, the json object contains only one element: `account_data`. Here's a realist example:
```json
"account_data": {
  "username": "@USERNAME",
  "password": "@PASSWORD",
  "email": "email UNIQUE REQUIRED",
  "firstname": "string",
  "lastname": "string",
}
```

### Syntax explanations

This object must only contain `KEY:VALUE` elements. Two values are reserved and must be present: `@USERNAME` and `@PASSWORD`. Note that the name of the corresponding key can vary to correspond to your expectations.
Any non-reserved value must be written as `<TYPE> [UNIQUE] [REQUIRED]`.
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

**Note** if you are using the SQLite storage, the `UNIQUE` tokens are applied in the table directly. If you want a field to not be unique anymore (or vice-versa) you'll have to apply the changes manually in the table. More generally, no migrations are implemented.