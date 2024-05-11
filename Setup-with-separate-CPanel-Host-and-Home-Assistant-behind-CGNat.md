If you have a shared host available this option may be simpler than the Cloudflare Argo Tunnel. It requires less running on the HA instance, but does require that the shared host can be accessed by https.
First create a sub-domain on your shared host. Following the example naming in DOCS etc this would be tesla.example.com. Note that I also created ha.example.com but I don't see why this is needed.
Ensure that it is accessible via https. My host runs AutoSSL which automatically gets a certificate from Lets Encrypt. This is not the certificate that Tesla wants to see, just one to allow https into the host.
Then follow the DOCS instructions:-
* Install the proxy addon.
* Configure the addon with your domain name
* Start the addon. It will initialize and then stop itself after a few seconds. Refresh the page to verify it stopped.
* Copy the com.tesla.3p.public-key.pem from the home assistant share folder to the https://tesla.example.com/.well-known/appspecific/ folder on the shared host. You will probably have to create the appspecific folder.
* Check that the public key is visible at https://tesla.example.com/.well-known/appspecific/com.tesla.3p.public-key.pem and does not cause any errors. 
* Follow the rest of the DOCS instructions starting from "Request application access at developer.tesla.com"
