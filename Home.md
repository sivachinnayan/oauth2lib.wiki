Welcome to the oauth2lib wiki!


### Mermaid md
```
sequenceDiagram
participant App
App->>Provider: Request
App->>Provider: Token
Provider-->>App: Authorization code
App->>Provider: Exchange Code for token
Provider-->>App: Token Response
App->>Provider: Use token to call provider api 
```
