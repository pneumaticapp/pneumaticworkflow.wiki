## Public API: Templates

You can use Pneumatic's API to:
 
* retrieve all the templates from your account that you have access to (that you've been added as an owner to)
* retrieve a specific template
* create a new template in Pneumatic

## Getting all Templates

To retrieve all the templates you have access to in your account, you can use the following Python code:
```
import requests

api_key = 'your_api_key'
headers = {
  'Authorization': f'Bearer {api_key}'
}

r = requests.get('https://api.pneumatic.app/templates', headers=headers)
```
This will return a json structured as follows:
```
{
  "count": 10,
  "next": "str",
  "previous": "str",
  "results": [
    {
      "id": 1,
      "name": "Sample Template",
      "tasks_count": "int",
      "performers_count": "str",
      "template_owners": ["int"],
      "is_active": "bool",
      "is_public": "bool",
      "is_embedded": "bool",
      "description": "str",
      "kickoff": {
        "id": "int",
        "description": "str",
        "fields": [
          {
            "name": "str",
            "type": "str",
            "order": "int",
            "is_required": "bool",
            "description": "str",
            "api_name": "str",
            "selections": [
              {
                "id": "int",
                "value": "str"
              }
            ]
          }
        ]
      }
    }
  ]
}
```

If you pass in the limit/offset parameters, the structure of the response is as follows:

```
{
  "count": 123,
  "next": "next page link", // If this is the last page then "next" is null
  "previous": "prev page link", // If this is the first page then "previous" is null
  "results": [...] // list of templates
}
```