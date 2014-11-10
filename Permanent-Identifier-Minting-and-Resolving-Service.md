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

- `referent` (optional). A string of information about the entity for which the id is to be minted. This might be database or system identifier, or a URL.

- `resolve_to` (required). The URL to which the permanent id should resolve. The value may include a substitution string `__ID__` which will be replaced with the newly minted identifier.

Responses

- `201 Created` - Return permanent identifier URL
- `400 Bad Request` - syntax error
- `403 Forbidden` - operation not allowed

Example

```
POST /mint?referent=http://example.com/foo/bar&resolve_to=http://example.com/__ID__
```

### update (optional)

Update the minted id referent (URL).

```
PATCH /{id}
```

Parameters

- `resolve_to` (required). See note on the `resolve_to` parameter of [mint](#mint).

Responses

- `200 OK` - success
- `400 Bad Request` - syntax error
- `403 Forbidden` - operation not allowed
- `404 Not Found` - id not found

Example

```
PATCH /abcdef?resolve_to=http://example.com/spam/eggs/
```