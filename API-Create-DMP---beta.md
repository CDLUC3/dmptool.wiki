[API Overview](API-Overview---beta)

This API endpoint is available through the _protected_ (aka OAuth) [authentication method](API-Authentication---beta). It allows you to create DMPs on behalf of a user.

A typical scenario would be that your system allows a user to select from a [list of available DMP templates](API-Fetch-List-Templates--beta) and then pass the selected template id in your request.

Please note that we currently only allow you to specify high level information to seed the DMP. The user must then sign in to the DMPTool to continue filling out the DMP.

If the user does not have an account within the DMPTool, they will be sent an invitation to sign up.

```shell

```

If the request was successful, you will receive an `HTTP 201 Created` message along with the following JSON:
```json

```


