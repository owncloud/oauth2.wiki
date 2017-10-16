![Sequence Diegram](http://www.plantuml.com/plantuml/png/pLNTJjim6BtlKtpA1NTDADCOYbQcGZTM3TQkF-fDfSgDFnQlhctPJgjkDtiGdeudcPqs9K20QI2ncyYnFvzpV7niayHA3ItE4gpbNwWVmobdA6mCN7vdehRvy_ro9Kwvp6WCPn-7a5ghJ1n5OHX6nXARcL2bgbOKbO4EzlUX-wKIgTVlzZvrlhPlmQrmHico4ggFHabX43uZeQWX68_7zLPcKpVA4c8nXXCasere97pH30gG82ZnxrR8Z4K1KkJqZftBXF1K6XiVDXgDDwKftK4CKhbY9c2cvSgWdeYoQAAKYIHnKWuY_vMQ_SGF4w6tYgTshR2PI8fx4v7ak5D6c--DN22Zntk-aZADYPrccZKV4DGTU34d6m5RHQ-XOwlWNYnUGqiv9pjd-jk9O2MSvq5-IF8T_pQfVnApq-wL4TtlNJ16LMWvzQ0rDroDD2F9tCCLV2-iqXdkwWY7Lk4-ZFhd___k3LE4wzzNRJHpAzNslBeES9guF-VCdTcLp3XrPtYEe50lc36-rwsQ90aQ0skPQT-McR0tjzkEmobstZlGdJUkNMrDhpjuOM-Ud-lgIKw29stEZdvyqpXSfaiVlzAYYgklkCB_5gBoydxS5iMYPIEoSexYaMS1wl0hsEpODAyDuc2qxXrsn6KwmjlKbHb_QbloiDHDbbDSPlmPwRy7LRb5__RSHHFHAjFi7h8RC-ZRexDrw2sfjlCTN6JSileWVux_0000)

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
