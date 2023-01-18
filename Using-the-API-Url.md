Here is an example on how to use the API Url
```
curl -H "X-Eve-Service: <service_name>" <API_Url>/api/v1/deployments

-H 'accept: application/json'

-H 'Authorization: Bearer <Bearer_Token>'

{
<deployment_json_object>
} 
```

Note: Copy the <API_Url> , <service_name> and <Bearer_Token> from SaaS console.