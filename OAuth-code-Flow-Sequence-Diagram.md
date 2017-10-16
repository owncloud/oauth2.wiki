```plantuml
@startuml
actor Alice
Alice -> Client: login
Client -> ownCloud: GET https://.../status.php
ownCloud -> Client: 200 OK
Client -> ownCloud: PROPFIND https://.../webdav
ownCloud -> Client: Response Header "WWW-Authenticate: Bearer realm="ownCloud""
Client -> Client: listen on http://localhost:61113
Client -> OS: open in browser\nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&\nredirect_uri=http://localhost:61113
OS -> Browser: open \nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&\nredirect_uri=http://localhost:61113
Browser -> ownCloud: GET\nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&\nredirect_uri=http://localhost:61113
ownCloud -> Browser: Redirect to Login
Browser -> ownCloud: GET \nhttps://.../login
ownCloud -> Browser: Redirect to IDP
Browser -> IDP: GET \nhttps://idp.tld/...
IDP -> Browser: Redirect back to ownCloud
Browser -> ownCloud: GET \nhttps://.../login
ownCloud -> Browser: Redirect to original Authorize URL
Browser -> ownCloud: GET\nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&\nredirect_uri=http://localhost:61113
ownCloud -> Browser: The “Desktop Client“ application would like permission to access your account
Alice -> Browser: click “Authorize“
Browser -> ownCloud: POST\nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&redirect_uri=http://localhost:61113
ownCloud -> Browser: Redirect http://localhost:61113?\ncode=b8jQreTvhv...
Browser -> Client: GET http://localhost:61113?\ncode=b8jQreTvhv...
Client -> ownCloud: POST\nhttps://.../apps/oauth2/api/v1/token
ownCloud -> Client: 200 OK - {"access_token":"UyP6InfhUe...
Client -> Browser: Redirect to https://.../apps/oauth2/authorization-successful
Browser -> ownCloud: GET\nhttps://.../apps/oauth2/authorization-successful
ownCloud -> Browser: 200 OK
Client -> ownCloud: PROPFIND https://.../webdav/\nAuthorization: Bearer UyP6InfhUed58Gy....
ownCloud -> Client: 207 Multi-Status
@enduml
```
