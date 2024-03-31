### How do I know if I need to use this proxy?

You may see this error in Home Assistant log:

> DEBUG (MainThread) [teslajsonpy.connection] 403: {"response":null,"error":"Tesla Vehicle Command Protocol required, please refer to the documentation here: https://developer.tesla.com/docs/fleet-api#2023-10-09-rest-api-vehicle-commands-endpoint-deprecation-warning","error_description":""}


## Common errors and potential causes

### Invalid domain. Domain must be registered with a certificate authority.
- If you're using an exotic TLD it might not be allowed by Tesla
- Your SSL certificate is invalid or signed by a Root CA not trusted by Tesla
- Your public key is not accessible at the well-known endpoint
- You just need to wait a few hours for DNS to propagate