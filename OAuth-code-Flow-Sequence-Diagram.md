![Sequence Diagram](http://www.plantuml.com/plantuml/png/rLRHRXex47tVhnZnS9L8TzcGUvj6AAGXIPj6JGk5eBmW8MCFNHTZMxONHFlI3-dNzKlgtMKtImgA4Y55pKEq7i-SEJupzd1c7J4kcOc0KASCj0Md66XluvHh8XrS28xIhPaw_RNbkL4BYsRDfXRoGgY4hHclBxj1bW32qnLk4uJwmcMGhxozZ6p2rTjRY9tJjXb5zNezybHTOkiwreNxIHXM_0yF3g3pOIDKjzVflhl-TBc6jy0n8_EWy8Ammkh_WmOC94bSh0p_XWmMtCNGGwkLj0ZlaJ0qKBkxkmlRtid7S4eSDk4SYV4x1ecOjMe5Tgq6UqGoKDxLmCCec26DYUHsPly5FW4o9roGiS3zW0XNGAPaxhSgnooLvDQX12MpK_f32aM9Y9LrpQD6e_5V9QJJRuBItfbB6EVb6yggDaHh6waqvM5Kgl1cACrAWP5RQcnHnV2VeQGPxeYprebLC-Jir1iDCcwGkb5YU6iBeKxVaodwPyNe9NYi6FpHVY_1PQqTIsbwgqXm2cxI6xELymC1y-lrEAY_crL8lto8nfckEy5IrC1lRu4Q4phrU2MdNVFqedj78g1TL006lPk_e8AtCSAl7pylqKwTqgjBwmtWIOdq6U1Ama8bWe7WKmIDPiQjJQrE0Q4KhOMbIapwhHBfYgUqaeDwopJDKehZlpThq-tqTopE3ffxSvJda6PjZO-_VZPuEu_ddcxrLBcMMRsV1977FKaNpQDv8t9gYdBJu2Y648JmlPRNR9GvrvgrmR9xT2qdyG2hkRVr-MELoVebj4cMOvA8vzs0pL2Rg_IyyHeDPRkQfvoGztAmLyTNoxh_swReQ_YO2CV3VlO3841X4IP4YFAnEIUMqtn0xYa3H6PpDZUKitL_1zIpF4-XAbbmvlybC_4R)

```plantuml
@startuml
actor Alice
participant Client
participant OS
participant Browser
participant ownCloud
participant IDP
Alice -> Client: login
Client -> ownCloud: GET https://.../status.php
Client <-- ownCloud: 200 OK
Client -> ownCloud: PROPFIND https://.../webdav
ownCloud --> Client: 401 Unauthorized with Response Header "WWW-Authenticate: Bearer realm="ownCloud"" (and other WWW-Authenticate mechanisms, if available)
alt Bearer auth available
Client -> Client: listen on http://localhost:61113
Client -> OS: open in browser\nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&\nredirect_uri=http://localhost:61113
OS -> Browser: open \nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&\nredirect_uri=http://localhost:61113
Browser -> ownCloud: GET\nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&\nredirect_uri=http://localhost:61113
ownCloud --> Browser: Redirect to Login
Browser -> ownCloud: GET \nhttps://.../login
ownCloud --> Browser: Redirect to IDP
Browser -> IDP: GET \nhttps://idp.tld/...
IDP --> Browser: Redirect back to ownCloud
Browser -> ownCloud: GET \nhttps://.../login
ownCloud --> Browser: Redirect to original Authorize URL
Browser -> ownCloud: GET\nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&\nredirect_uri=http://localhost:61113
ownCloud --> Browser: The “Desktop Client“ application would like permission to access your account
Alice -> Browser: click “Authorize“
Browser -> ownCloud: POST\nhttps://.../apps/oauth2/authorize?\nresponse_type=code&\nclient_id=<someid>&redirect_uri=http://localhost:61113
ownCloud --> Browser: Redirect http://localhost:61113?\ncode=b8jQreTvhv...
Browser -> Client: GET http://localhost:61113?\ncode=b8jQreTvhv...
Client -> ownCloud: POST\nhttps://.../apps/oauth2/api/v1/token
ownCloud --> Client: 200 OK - {"access_token":"UyP6InfhUe...
Client --> Browser: Redirect to https://.../apps/oauth2/authorization-successful
Browser -> ownCloud: GET\nhttps://.../apps/oauth2/authorization-successful
ownCloud --> Browser: 200 OK
Client -> ownCloud: PROPFIND https://.../webdav/\nAuthorization: Bearer UyP6InfhUed58Gy....
ownCloud --> Client: 207 Multi-Status
else fall back to Basic auth (or another auth mechanism)
Client -> ownCloud: PROPFIND https://.../webdav/\nAuthorization: Basic ....
ownCloud --> Client: 207 Multi-Status
end
@enduml
```

to edit go to [PlantUML](http://www.plantuml.com/plantuml/uml/rLRHRXex47tVhnZnS9L8TzcGUvj6AAGXIPj6JGk5eBmW8MCFNHTZMxONHFlI3-dNzKlgtMKtImgA4Y55pKEq7i-SEJupzd1c7J4kcOc0KASCj0Md66XluvHh8XrS28xIhPaw_RNbkL4BYsRDfXRoGgY4hHclBxj1bW32qnLk4uJwmcMGhxozZ6p2rTjRY9tJjXb5zNezybHTOkiwreNxIHXM_0yF3g3pOIDKjzVflhl-TBc6jy0n8_EWy8Ammkh_WmOC94bSh0p_XWmMtCNGGwkLj0ZlaJ0qKBkxkmlRtid7S4eSDk4SYV4x1ecOjMe5Tgq6UqGoKDxLmCCec26DYUHsPly5FW4o9roGiS3zW0XNGAPaxhSgnooLvDQX12MpK_f32aM9Y9LrpQD6e_5V9QJJRuBItfbB6EVb6yggDaHh6waqvM5Kgl1cACrAWP5RQcnHnV2VeQGPxeYprebLC-Jir1iDCcwGkb5YU6iBeKxVaodwPyNe9NYi6FpHVY_1PQqTIsbwgqXm2cxI6xELymC1y-lrEAY_crL8lto8nfckEy5IrC1lRu4Q4phrU2MdNVFqedj78g1TL006lPk_e8AtCSAl7pylqKwTqgjBwmtWIOdq6U1Ama8bWe7WKmIDPiQjJQrE0Q4KhOMbIapwhHBfYgUqaeDwopJDKehZlpThq-tqTopE3ffxSvJda6PjZO-_VZPuEu_ddcxrLBcMMRsV1977FKaNpQDv8t9gYdBJu2Y648JmlPRNR9GvrvgrmR9xT2qdyG2hkRVr-MELoVebj4cMOvA8vzs0pL2Rg_IyyHeDPRkQfvoGztAmLyTNoxh_swReQ_YO2CV3VlO3841X4IP4YFAnEIUMqtn0xYa3H6PpDZUKitL_1zIpF4-XAbbmvlybC_4R)

CAUTION: This protocol relies on Location: headers being passed on verbatim. Third party network components may unexpectedly rewrite HTTP to HTTPS in Location headers. Such behaviour is encouraged by the widely present 'Upgrade-Insecure-Response: 1' header. Such behaviour breaks the OAuth protocol.