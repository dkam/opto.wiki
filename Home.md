#Welcome to the opto wiki!

## HTML Checks

### Referrer Policy not set
When following a link, the browser may populate a **referer** header which the receiving website can use to track where clicks come from.  Sites can specify a browser includes no referrer, a full URL along with several other options. Read more [here](https://w3c.github.io/webappsec-referrer-policy/#referrer-policy-states).

### App Links
Websites can display links to iOS apps. Check [iTunes](https://developer.apple.com/library/ios/documentation/AppleApplications/Reference/SafariWebContent/PromotingAppswithAppBanners/PromotingAppswithAppBanners.html) documentation for more info. 

## SSL Checks
[QualSys](https://www.ssllabs.com/ssltest/analyze.html) provide an excellent suite of SSL tests.  Mozilla have a [guide](https://wiki.mozilla.org/Security/Server_Side_TLS) and a [configuration generator](https://mozilla.github.io/server-side-tls/ssl-config-generator/) for best practice setup. 

### Check Protocols ( Via NPN & ALPN )
HTTPS servers may advertise various protocols via NPN ( Next Protocol Negotiation ) or the more recent [ALPN](https://en.wikipedia.org/wiki/Application-Layer_Protocol_Negotiation) (Application Layer Protocol Negotiation).  This checks for server support of HTTP2, Speedy and HTTP1.1.  

Currently this code only works with NPN. 

### Check HSTS
Checks for the [HTTP Strict Transport Security](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) HTTP headers.

### Check HTTPS Redirect
Checks for redirection from HTTP -> HTTPS.

### Check Certificate Expiry
Check SSL Certificates have at least 30 days of validity.