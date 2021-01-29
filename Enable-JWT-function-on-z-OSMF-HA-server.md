JWT must be enabled for all z/OSMF instances in Sysplex. Please follow the link below to enable JWT:
https://www.ibm.com/support/knowledgecenter/SSLTBW_2.4.0/com.ibm.zos.v2r4.izua300/izuconfig_EnableJSONWebTokens.htm

Note:

To build the JWT token, all z/OSMF instances should be pointed to the same `keyAlias` parameter of JWT builder. This attribute is used to locate the private key for signing the token with an asymmetric algorithm. The value is the server certificate name which is identical in all z/OSMF servers.
`DefaultzOSMFCert.IZUDFLT` is the default certificate name.

`<jwtBuilder id="zOSMFBuilder" issuer="zOSMF" keyAlias="DefaultzOSMFCert.IZUDFLT" expiresInSeconds="${izu.ltpa.expiration}"/>`


