![Sequence Diagram](http://www.plantuml.com/plantuml/png/rLNTRjCm5BxlKnpbOdTfrY765Ar3tGfZOYEbF-fDfSfDpeYfQrksqwfmmuFmT3m9Tfg4T6iPWaeJDr5yVFoTpz_vCOcDKD1XDCQ69ChGc4h23LmnYjnicQB1rl9IYPL6jMKJAtx5H9Pi6M-wlKOU0FoB0ZS49ZvHtjYidBqy6SBrco6anaWT1a6psGoq8IRJJPdAqltSzsl-9yV74BtV2TNhHxstDn-wMtWhd2LasIYzmA-nwgEMWck4TqWILE2DnsE_avdKxjAO60pX4ecoEme9MxIz4iNpQWIgEr9ja8FWUNmRdecOi5He4vwsMgqNjIFH80GXhJFbCDi8E-5rraHA7GXYgPm4xYiK_OAl9rmLZATcBR4TYmIF9ZpESQSqQPzhiK2QN1mvpuGgZCqqKxIzXr0qS6IAp1QCdeD7mU1HOJm7bwr2gQJf5oV12BZDQtaVvmS2RWh_QL3NDJL8kto8HXFPD2nng0sxlGTgHkAvmwjQyy0yhUZMaJ3eb1c0KV_sFyZWC4NuyUrx5_NS25aqhJM09SLSirFRk2kHiSGsyXn1ebfGhPtLNfl4CMeDQv4fzoyoEooh8LV5i9Ij-XQq4iV-xzQc5mqEBCu1YdltASl1HMtFpZv_L3XSfajNWhLRbGEm7EL_2h5pXlzU5qc3PIimOevyzqZVF0_WmrTlaxDfxko5tcZTExtXz-a8wx7trVbJcSdhnTTP7kC-O__G0O-WTcVfxnw-OC8xzJZLY_PBZkJbsVMwwKJPe-WhkCkOeVuWVvf_0W00)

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
ownCloud --> Client: Response Header "WWW-Authenticate: Bearer realm="ownCloud""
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
@enduml
```

to edit go to [PlantUML](http://www.plantuml.com/plantuml/uml/rLRTRjCm5BxFKnpbOdTfrY765ArZtGPZOYEbNTMRIfMRd15JrxPifrNXXWVXwNWIx3G9wTOo19CcRghu-FWxdx_puvvgGvJ9vymZYH4Akemcw4bhemcLX1iuPnIvsJ35WutbcH9BZMh39fRyd8aytJ1UNVIy8W049oLk14nyejnRhvozEXd1vPjRo8oHEWh3LgiLMgecrosPoShzE0WQ_WVx-n2_tmhLwyUzjrSVBZRmbZXDoSAhl21eiEgZbe9hX7T8KbJWZqQZe9kRpExIX1YCu0o9iZiA2Pjt_0h5zni4wZjIRP23u4Ly6vw9XB1CQ1CTjjlj5uqZyI028QqpvJ1T2plcJTP4IXqAOgaSXEvNAFe5Nu-vAXbFp4fY9n4fxervKk1EQDevrcAED3tPSvufLPYOIQvePmUXUE38b9aj6Jq7ZvB1Wy9u3YuRXL9BqozFWX5mNTJoBixt15mN_kEWhciQa7Pv7uscicLOwb0zkxq3QagIcSEhM_E9ULhHhIDXqAqo0CF-zN-GmTiCuSUtxnUePqR8iccj0ImfvfgTsiPTYfobjf5d21BLd6hjhFRQ94bGQrY9NBblaTjXMG-vEeQbRDMteBKuzdkxDhruyCJYF45nRpzbERYedUdHvuyARnVPmfLWurRL0An6-Pz2R9tXlzT5qd3H3esO8Ty-qjVF0mJmrL_dR58u-v4_NFKEh_XTDiHcx5rr_bXcYde9T5x4kClPFtJ00wZjMVgxXoySysupJlsY_P8ZVNbqkMevKNOe-WfkScPeC2YUPkyKUMh_I_m4)