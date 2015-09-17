# radon_terms

## List all terms

**GET** : http://example.com/api/v1.0/radon_terms/{QUERY}
				
name|тип|required|source|description|
--- | --- | --- | --- | ---
key|string|yes|param|Authorisation key.|

**Example**: http://example.com/api/v1.0/radon_terms?key=4343

**Responce**:
```json
[
  {
    "id": "34",
    "title": "dreg",
    "category": "Tags",
    "system_title": "tags"
  },
  {
    "id": "25",
    "title": "clipracobrus",
    "category": "Uaanuvidri",
    "system_title": "uanuvidri"
  }
]
```

# radon_nodes

## Create or update nodes

**POST** : http://example.com/api/v1.0/radon_nodes
				
name|тип|required|source|description
--- | --- | --- | --- | ---
key|string|yes|post body|Authorisation key.
publication|array|yes|post body|Node object.
user|array|yes|post body|User with email

# radon_user

## Create a user

**POST** : http://example.com/api/v1.0/radon_user
				
name|тип|required|source|description
--- | --- | --- | --- | ---
key|string|yes|post body|Authorisation key.
account|array|yes|post body|The user object

# radon_user_disable

## Create a user

**POST** : http://example.com/api/v1.0/radon_user_disable
				
name|тип|required|source|description
--- | --- | --- | --- | ---
key|string|yes|post body|Authorisation key.
mail|string|yes|post body|The user email

# radon_user_delete

## Delete a user

**POST** : http://example.com/api/v1.0/radon_user_delete
				
name|тип|required|source|description
--- | --- | --- | --- | ---
key|string|yes|post body|Authorisation key.
mail|string|yes|post body|The user email