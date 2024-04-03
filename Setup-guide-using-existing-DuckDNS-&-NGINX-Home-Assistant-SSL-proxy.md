This guide covers the "Prerequisites" section of the official [DOCS.md](https://github.com/llamafilm/tesla-http-proxy-addon/blob/main/tesla_http_proxy/DOCS.md) in greater detail with specifics for use with [DuckDNS](https://github.com/home-assistant/addons/tree/master/duckdns) & [NGINX Home Assistant SSL proxy](https://github.com/home-assistant/addons/tree/master/nginx_proxy). 
It assumes that your Home Assistant instance is already (or was/can be *) accessible securely via the above add-ons with Let's Encrypt enabled in the config for NGINX. 

Please have the official DOCS open to refer to.


### Duck DNS
First log in to [duckdns.org](https://www.duckdns.org/) and create a unique subdomain for the Tesla HTTP Proxy i.e. mytesla.duckdns.org
Check your new domain with https://dnschecker.org/, and do not continue until this passes most, ideally all. (This can take a while, up to 48 hours, but usually within 4 or sooner)

Add your new tesla domain to the domains section of the DuckDNS add-on, adding aliases shouldn't be required.

```yml
domains:
  - myha.duckdns.org
  - mytesla.duckdns.org
```

The add-on will restart upon saving. Check the log to ensure the SSL certificates are valid:

> + Responding to challenge for mytesla.duckdns.org authorization...
>  + Challenge is valid!

If the log shows domain conflict or doesn't pass the challenge, try waiting a minute and restarting the DuckDNS add-on.


### NGINX Home Assistant SSL proxy
Next configure NGINX as shown in the DOCS, likely just requiring the addition of the customize section.
Save and restart the add-on, the log should show no errors.


### Tesla HTTP Proxy
Then configure the Tesla HTTP Proxy add-on as described in the DOCS. Noting that the FQDN should be your new tesla specific address.
If you have already run this add-on before this point, you will need to delete [these files](https://github.com/llamafilm/tesla-http-proxy-addon/wiki/Read-this-before-asking-for-help#troubleshooting-steps) the easiest way is likely with a SSH terminal add-on with the following commands

`rm /share/nginx_proxy/nginx_tesla.conf`
`rm /share/tesla/*.*`

Ensure "Regenerate Tesla authentication" is on and then start the add-on.

View the logs, success will have the following line in blue:
>  NOTICE: Request application access with Tesla, then fill in credentials and restart addon.

Continue as per the DOCS

### *
If your HA instance was accessible, but you now have DuckDNS and/or NGINX disabled for security reasons, please read on.
Using a bogus domain in Nginx, and only the tesla domain in DuckDNS, should allow the tesla proxy to function without opening HA to the world.