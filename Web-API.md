# [[ Records ]]
- `GET /api/records`
```` JSON
{
  "links": [
    { "rel": "houses", "href": "/api/records/houses" }
  ]
}
````
- `GET /api/records/${pluralRecordName}`
    - Url parameters may be optionally added
- `GET /api/records/${pluralRecordName}/${recordId}`
- `GET /api/records/${pluralRecordName}/${filterName}`
    - Url parameters may be optionally added
- `POST /api/records/${pluralRecordName}`
- `PUT /api/records/${pluralRecordName}/${recordId}`
- `DELETE /api/records/${pluralRecordName}/${recordId}`
# [[ Documentation ]]
- `GET /api/docs`
- `GET /api/docs/${pluralRecordName}`
# [[ Schema ]]
- `GET /api/schema`
- `GET /api/schema/${pluralRecordName}`
