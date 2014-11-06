A RESTful web service for minting permanent identifiers and resolving minted identifiers to target URLs.

## Services

### resolve

Resolve the permanent identifier.

`GET /{id}` 

Parameters - None

Responses

- `302 Found` - Redirect to the target URL.
- `404 Not Found` - Permanent ID does not exist.

### mint

Request a new permanent identifier

`POST /mint`

Parameters

?

Responses

- `201 Created` - Return permanent identifier URL
- `403 Forbidden`

### refer

Update the minted id referent (URL).

`PATCH /{id}`

Parameters

- `url`

Responses

- `200 OK`
- `403 Forbidden`

`404 Not Found`

