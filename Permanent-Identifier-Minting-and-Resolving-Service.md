A RESTful web service for minting permanent identifiers and resolving minted identifiers to target URLs.

## Services

### resolve

Resolve the permanent identifier.

```
GET /{id}
```

Parameters - None

Responses

- `302 Found` - Redirect to the target URL.
- `404 Not Found` - Permanent ID does not exist.

### mint

Request a new permanent identifier

```
POST /mint
```

Parameters

- `refer_to` (required). The value may include a substitution string `__ID__` which will be replaced with the minted identifier.

Responses

- `201 Created` - Return permanent identifier URL
- `400 Bad Request` - syntax error
- `403 Forbidden` - operation not allowed

### refer

Update the minted id referent (URL).

```
PATCH /{id}
```

Parameters

- `refer_to` (required). See note on the `refer_to` parameter of [mint](#mint).

Responses

- `200 OK` - success
- `400 Bad Request` - syntax error
- `403 Forbidden` - operation not allowed
- `404 Not Found` - id not found

