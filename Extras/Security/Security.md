## {eac}Doojigger - Site Security  
[![EarthAsylum Consulting](https://img.shields.io/badge/EarthAsylum-Consulting-0?&labelColor=6e9882&color=707070)](https://earthasylum.com/)
[![WordPress](https://img.shields.io/badge/WordPress-Plugins-grey?logo=wordpress&labelColor=blue)](https://wordpress.org/plugins/search/EarthAsylum/)
[![eacDoojigger](https://img.shields.io/badge/Requires-%7Beac%7DDoojigger-da821d)](https://eacDoojigger.earthasylum.com/)
[![Sponsorship](https://img.shields.io/static/v1?label=Sponsorship&message=%E2%9D%A4&logo=GitHub&color=bf3889)](https://github.com/sponsors/EarthAsylum)

<details><summary>Document Header</summary>

Plugin URI:         https://eacDoojigger.earthasylum.com/  
Author:             [EarthAsylum Consulting](https://www.earthasylum.com)  
Last Updated:       17-Nov-2026  
Contributors:           [earthasylum](https://github.com/earthasylum),[kevinburkholder](https://profiles.wordpress.org/kevinburkholder)  
Donate link:        https://github.com/sponsors/EarthAsylum  
Requires EAC:       3.3.4  
WordPress URI:      https://wordpress.org/plugins/search/earthasylum/  
GitHub URI:         https://github.com/EarthAsylum/docs.eacDoojigger/wiki/  

</details>

> {eac}Doojigger Security Extension.

### Description

The Security Extension of {eac}Doojigger enables general security options, Server-Side CORS (Cross-Origin Resource Sharing), and Risk Assessment tools providing a general-purpose, effective, and easy to use "firewall" to your WordPress site.

Live traffic monitoring; Blocks malicious requests and brute-force attacks; Enforces strong passwords and limited login retries; Mitigates URL scanning; Disables file changes, REST/JSON request, XML requests, and oEmbed requests; Validates HTTP headers; Apply CORS rules to API requests and specific URLs; Performs risk assessment based on internal rules and any of six third-party services.

#### Table of Contents

+   [Security Settings](#security-settings)
+   [Server Side CORS](#server-side-cors)
+   [Content Security Assistant](#content-security-asssistant)
+   [Risk Assessment](#risk-assessment)

- - -

#### Security Settings
 
__Change Login URI__

Security by obscurity: Change the name of the well-known 'wp-login'. Users must login at this url before accessing the WordPress dashboard.

__Add Secure Nonce__

Add and verify a hidden 'number-used-once' security token to the login/reset forms to block malicious attacks.

__Password Policy__

Password policies for user profiles (enforce strong passwords).

__Account Login Attempts__

Lock the user account after n login attempts (0 = unlimited).

__Account Lock Time__

Lock the user account for n minutes after failed login.

__Disable File Changes__

WordPress supports online editing of theme and plugin code as well as automated core, theme, and plugin updates. These options disable editiing and file modifications. Disable file changes for everyday operation and enable when applying updates.

__Disable REST Requests__

REST (REpresentational State Transfer) API (Application Program Interface) - This option hides API index lists and may disable WP Core API URLS, un-authenticated requests, or all REST API URLs. Additionally, JSON requests to non-api URLs (often used in attacks) can be blocked.

+   API Index List
+   WordPress Core APIs
+   Un-Authenticated APIs
+   All REST APIs
+   Non-REST JSON Requests

__Disable XML-RPC__

XML (eXtensible Markup Language) RPC (Remote Procedure Call) - XML-RPC may be used to attempt unauthorized access or to overload the site in a DDoS attack. Disable if XML-RPC is not needed.

+   XML-RPC Disabled
+   Non-RPC XML Requests

__Disable RSS/ATOM Feeds__

RSS/ATOM URLs may be used to attempt unauthorized access or to overload the site in a DDoS attack. Disable if RSS/ATOM feeds are not needed.

__Disable oEmbed exchange__

oEmbed is a format for allowing an embedded representation of a URL on third party sites.

__Suspicious Activity__

Options to flag what may be suspicious activity, such as repeated scanning of invalid URLs (404) or URLs that reveal sensitive data (user names). '404 Page Not Found' is treated as a low-level 'concern' where allowed to a limited number of times based on the Risk Assessment limit and threshold. 'Hide Author Pages' delivers a '404 not found' (treated as above) for any author pages, and removes the author user name from the URLs.

__Require HTTP Headers__

Require the presence of an HTTP header in all requests. If your web site is behind a CDN or proxy (e.g. CloudFlare), you may be able to use a CDN-specific (or custom) http header and verify its existance to block any attempt to bypass the CDN. You may enter the header name or header:value to validate a specific value.

__Block HTTP Headers__

Many bots or suspicious browsers include detectable http headers. Use this list to look for and block requests with any of these headers. You may enter the header name or header:value to block a specific value.

__Disable Site URIs__

Certain site URIs should be unavailable or may present a security concern. This option allows you to block access to those URIs. Enter URIs, 1 per line, starting with '/'. For example '/category/name/' or just '/category'

__Block IP Addresses__

Block specific IP addresses or host/referrer names. Enter addresses or subnets 1 per line.
```
    192.168.100.1 or 192.168.100.0/16  
    2001:0db8:85a3:08d3:1319:8a2e:0370:7334  
    maliciousdomain.com  
```

__Global Cookie Flags__  

| Cookie Flag       | Description   |
| ---               | ---           |
| HTTP Only         | Refuses access to cookies from JavaScript. This setting prevents cookies snatched by a JavaScript injection. |
| Secure (SSL)      | Allows access to cookies only when using HTTPS. If the website is only accessible via HTTPS, this should be enabled. |
| SameSite (strict) | Cookies will only be sent in a first-party context and not be sent along with requests initiated by third party websites. |

__Cookies to Exclude__

Exclude these cookies when applying flags. Cookies may need to be accessable from the browser as well as the server, or with both http and https, or by 3rd parties (often for tracking).

__WP Heartbeat Time__

Although not a security concern, WordPress pings the server every 15 to 60 seconds. This option can be used to slow it down and lessen resource usage.

__Disable Front-End Heartbeat__

Often the WordPress heartbeat ping is not needed on the site's public front-end. It can be disabled here but may be required by WordPress scheduled tasks or certain plugins and themes.

- - -

#### Server Side CORS

Cross-origin resource sharing (CORS) is a security mechanism that allows a web page to access resources from a different domain than the one that served the page.

__CORS Options__

These options implement basic CORS security at the server level helping to prevent malicious activty from browser & non-browser sources.

+   Apply CORS to REST requests
+   Apply CORS to XML-RPC requests
+   Apply CORS to AJAX requests
+   Apply CORS to Other Post requests
+   Use referring URL if no origin
+   Use IP address if no origin
+   Validate this site's origin to its IP address

__CORS Required URIs__

Require CORS security checks on these URIs, blocking access from unknown origins. For example, if the 'Use referring URL if no origin' option is enabled, and '/wp-admin/' is entered here, admin pages cannot be accessed directly but only from links from the site (with a valid referrer) after logging in.
Recommended: /wp-admin/, /wp-includes/, /wp-content/uploads/, but testing is important.

__CORS Origin Whitelist__

Allow API access from specific origin domains only. Enter origin URLs, 1 per line beginning with 'http://' or 'https://, or simply the ending domain name (e.g. 'http://api.trusted_domain.com' or '.trusted_domain.com').

__Allowed IP Addresses__

Allow these IP addresses regardless of origin domain. Enter 1 IPv4 or IPv6 address or subnet (CIDR) per line.

__CORS Exempt URIs__

Exclude site URIs from CORS security checks, allowing access from any origin. Enter URIs, 1 per line, beginning with /.

- - -

#### Content Security Assistant
 
Facilitates the creation of a comprehensive *Content Security Policy** (CSP) by adding a security nonce to script and style link tags.

__CSP Nonce__

These options assist in building a CSP by adding a common, request-specific security nonce to source and in-line script tags and stylesheet link tags (excluding inline styles).

__CSP Action__

Use the 'eacDoojigger_content_security_policy' action to apply the "Content-Security-Policy" header or the 'eacDoojigger_security_nonce' filter to retreive the security nonce value.

__*Actions & Filters*__

*content_security_policy* - Allows actors to add their CSP with the provided nonce.

    add_action('eacDoojigger_content_security_policy',function($nonce) {  
        header("Content-Security-Policy: script-src 'nonce-{$nonce}';");  
    });  

*set_security_nonce* - Allows actors to override the setting of the security nonce.

    add_filter('eacDoojigger_set_security_nonce',function($nonce) {  
        return $nonce;  
    });  

*security_nonce* - Allows actors to retrieve the security nonce.

    $nonce = apply_filter('eacDoojigger_security_nonce',false);  

- - -

#### Risk Assessment

Risk Assessment uses internal risk filters and optional RA provider extensions to obtain a risk level (0-100) based on IP address.

If more than one RA extension is enabled, each will be used, according to the '*Multiple RA Providers*' setting, until a risk level is obtained.

__Risk Assessment Limit__

Block access to the web site based on a risk assessment level of n or higher.

__Risk Assessment Threshold__

Block access (and report) after an IP address has been tagged (internally) at least n times in a 12 hour period.

>   When a risk event is registered with a default score ('auto' or 0), *Risk Assessment Limit* is divided by *Risk Assessment Threshold* to get the single event score. That score is then multiplied by the weight of the event type (fraud=1.5, threat=1.25, abuse=1.0, risk=0.75, concern=0.5).

__Multiple RA Providers__    

+   *Divergent*
    +   Check each RA until a risk assessment score is found, regardless of what that score is.  
+   *Convergent*
    +   Check each RA until and unless the risk assessment score reaches or exceeds the risk assessment limit.  
+   *Average*
    +   Sum the resulting scores of each RA and calculate the average of the scores.  

__Risk Assessment APIs__

+   *Asynchronous Assessment*

Performs the risk assessment via REST api rather than inline with the page load. For nefarious visitors, this means that the first request will be allowed but subsequent requests may be blocked; but, for legitimate visitors, initial page loads will be slightly faster.

+   *Remote API Enabled*

This API may be used to (externally) register high-risk requests to be blocked and reported (may be useful from proxy services like Cloudflare).
```
    /wp-json/eacDoojigger/v1/register_{type}?score=nn&reason=...&status=nnn&ip=... 
```
+   `{type}` : fraud, threat, abuse, risk, or concern.
+   `score` : a number from 1 to 100 or "auto" representing the risk level.
+   `reason` : a single string providing the reason, used for logging. Underscores are replaced with spaces.
+   `status` : the http status to use if/when the request is blocked (default=403).
+   `ip` : override the remote IP address.

__IP Block List__

When an IP address is blocked, save it to a block list file (ip_block_list.conf) in your WordPress root folder. This file may be used by your server or router to block requests before reaching WordPress.

__Request Rate Limit__

Limit the number of requests from the same IP source over a 10 minute period, blocking access, if exceeded, for up to 12 hours. This should be a number exceeding what would be considered normal for a human, but take into consideration legitimate scanning bots that may scan your entire site.

__Banned IP Addresses__

Treat additional IP addresses as high-risk (banned).

__Whitelist IP Addresses__

Allow these IP addresses regardless of risk assessment. 

>   When an allow list file (`ip_allow_list.conf`) is found in your WordPress root folder, the content is read and parsed for allowed IP addresses, overriding the risk assessment.

__Clear IP Address__

Clear/reset risk tracking for this IP address.

__*URL Parameters & HTTP Headers*__

In addition to (and independent of) the above wp-json *Remote API*, url parameters and http headers may be used to register high-risk requests.

+   Add a query value to any url:
```
    ?register_{type}={score};{reason};{status}
```
+   Add an http request header:
```
    X-Register-{type}: "{score};{reason};{status}"
```
+   `{type}` : fraud, threat, abuse, risk, or concern.
+   `{score}` : a number from 1 to 100 or "auto" representing the risk level.
+   `{reason}` : a single string providing the reason, used for logging. Underscores are replaced with spaces.
+   `{status}` : the http status to use if/when the request is blocked (default=403).

+   `X-{type}-Assessment-Score` (backward compatible) may be used as an alternative to the `X-Register-{type}` header.

For example, I have the following in my Apache config files to block access to invalid file extensions. This will redirect the request to the WordPress index file, register the threat and result in a `400 Bad Request` response. If repeated, this will eventually block the IP address.
```
	RewriteCond %{REQUEST_URI} (\.)(env|log|bak|sql|db|ini|conf|inc|git|dist|yml|yaml|svn|sh|crt|key|aws)$ [NC]
	RewriteRule .* /index.php [E=FW_BLOCKED:auto;illegal_file_type;400,L]

	RequestHeader set X-Register-Threat "%{FW_BLOCKED}e" env=FW_BLOCKED
```
\* *Note*: In this case only, 'Fraud' and 'Threat' will abort the request regardless of the score, whereas 'Abuse', 'Risk' and 'concern' register the score and only abort when the score reaches the *Risk Assessment Limit*. In all cases, future requests are only blocked when the score reaches the limit.

__*Actions & Filters*__

*register_{type}* - Allows actors to trigger a risk event. `{type}` = fraud, threat, abuse, risk, or concern.

    do_action('eacDoojigger_register_threat',$message,$score,$http_status);

*risk_assessment* - Allows actors to trigger a risk assessment (normally triggered by the `wp_headers` filter).

    do_action('eacDoojigger_risk_assessment');

*clear_risk_assessment* - Allows actors to clear any previous risk assessment.

    do_action('eacDoojigger_clear_risk_assessment', $ipAddress);

*risk_assessment_result* - Allows actors to process the risk assessment result.

    add_action('eacDoojigger_risk_assessment_result',function($ra_data) {...});

*risk_assessment_blocked* - Allows actors to process a risk event from internally registered or 3rd-party provider(s) when the event results in denied access.

	add_action('eacDoojigger_risk_assessment_blocked', function($ipAddress,$ra_data) {...});

*risk_assessment_unblocked* - Triggered when risk assessment data has been cleared for a given IP address,

	add_action('eacDoojigger_risk_assessment_unblocked', function($ipAddress) {...});

*risk_assessment_report* - Allows actors to process an internally registered risk event when the event results in denied access. May be used to report the event to a 3rd-party without reporting 3rd-party results.

	add_action('eacDoojigger_risk_assessment_report', function($ipAddress,$registered,$threshold,$limit) {...});

*risk_assessment_whitelist* - Allows actors to filter the IP whitelist.

	add_filter('eacDoojigger_risk_assessment_whitelist', function($whitelist) {...});

*risk_assessment_blacklist* - Allows actors to filter a blacklisted IP address.

	add_filter('eacDoojigger_risk_assessment_blacklist', function($ipAddress) {...});

*risk_assessment_data* - Allows actors to filter the risk assessment data before being processed.

	add_filter('eacDoojigger_risk_assessment_data', function($ra_data) {...});

*risk_assessment_provider* - Used by risk assessment provider extensions as part of the assessment.

	add_filter('eacDoojigger_risk_assessment_provider', function($ra_data) {...});

*register_risk_api_auth* - Allows actors to authorize and process a risk api event.

	add_filter('eacDoojigger_risk_api_register_request', function($authorized,$request) {...});

##### RA ([AbuseIPDB])

A project dedicated to helping combat abusive activity on the internet. This API utilizes the  AbuseIPDB database to block access based on the *abuse confidence level*.

__Priority__
- Priority (1-9) controls the execution order of multiple Risk Assessment providers.

__API Key__
- Your AbuseIPDB API Key enables IP abuse detection and reporting.

__Abuse Reporting__
- Report abuse attempts. File : create a CSV file that can be manually reviewed and uploaded. API : automatically transmit abuses through the AbuseIPDB API.

##### RA ([FraudGuard])

- A service designed to provide an easy way to validate usage by continuously collecting and analyzing real-time internet traffic. This API utilizes the FraudGuard database to block access based on the *fraud risk level*.

__Priority__
- Priority (1-9) controls the execution order of multiple Risk Assessment providers.

__API Username__
- Your FraudGuard username & password enables IP fraud detection.

__API Password__
- Your FraudGuard username & password enables IP fraud detection.

__Subscription Plan__
- Your plan information is used to determine the API version & features and to guide the rate limiting rules.

##### RA ([iPASIS])

IPASIS detects bots, fake users, and fraudulent interactions using advanced IP and email intelligence. This API uses IP lookup and calculates the risk score based on tor, proxy, vpn, abuse and/or hosting signals.

__Priority__
- Priority (1-9) controls the execution order of multiple Risk Assessment providers.

__API Key__
- Your iPASIS API Key enables IP risk detection.

##### RA ([IpGeoLocation])

IpGeoLocation provides geographical information about website visitors with any IPv4 or IPv6 address as well as a threat score with all paid plans. This API utilizes the IpGeoLocation database to block access based on the *threat score*.

__Priority__
- Priority (1-9) controls the execution order of multiple Risk Assessment providers.

__API Key__
- Your IpGeoLocation API Key enables IP threat detection.

__Subscription Plan__
- Your plan information is used to determine the API features and to guide the rate limiting rules.

##### RA ([IPQualityScore])

Check IP Fraud Scores Instantly with Real-Time Risk Analysis. Lookup IP scores for any IPv4 or IPv6 address. Detect high risk IP addresses and check IP fraud scores with accurate results worldwide.

__Priority__
- Priority (1-9) controls the execution order of multiple Risk Assessment providers.

__API Key__
- Your IPQS API Key enables IP risk detection.

##### RA ([Scamalytics])

The Scamalytics IP Fraud Risk API provides real-time risk assessments for any IP address, combining Scamalytics proprietary fraud intelligence with data from 10+ trusted external sources.

__Priority__
- Priority (1-9) controls the execution order of multiple Risk Assessment providers.

__API Username__
- Enter your Scamalytics Username to enable IP fraud detection.

__API Key__
- Enter your Scamalytics API Key to enable IP fraud detection.


#### Cloudflare Users

See the [{eac}Cloudflare] Doololly to create and update a Cloudflare IP blacklist and security rule using risk assessment results.

When a request is blocked by the {eac}Doojigger Risk Assessment process, add the remote IP address to the Cloudflare blacklist to prevent further access to the site. This creates or updates a Cloudflare IP list (Account → Configurations → Lists) and adds a security rule (Zone → Security → Security Rules) to block the list.


[AbuseIPDB]:			https://www.abuseipdb.com/user/165095
[FraudGuard]:			https://www.fraudguard.io
[iPASIS]:				https://www.ipasis.com/
[IpGeoLocation]:		https://www.ipgeolocation.io
[IPQualityScore]:		https://ipqualityscore.com/?r=11946441
[Scamalytics]:			https://www.scamalytics.com/
[{eac}Cloudflare]:      https://github.com/EarthAsylum/eacCloudflare

### Screenshots

1. Security settings
![Security](https://swregistry.earthasylum.com/software-updates/eacdoojigger/assets/screenshot-4.png)
