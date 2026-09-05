## {eac}Doojigger - Site Security  
[![EarthAsylum Consulting](https://img.shields.io/badge/EarthAsylum-Consulting-0?&labelColor=6e9882&color=707070)](https://earthasylum.com/)
[![WordPress](https://img.shields.io/badge/WordPress-Plugins-grey?logo=wordpress&labelColor=blue)](https://wordpress.org/plugins/search/EarthAsylum/)
[![eacDoojigger](https://img.shields.io/badge/Requires-%7Beac%7DDoojigger-da821d)](https://eacDoojigger.earthasylum.com/)
[![Sponsorship](https://img.shields.io/static/v1?label=Sponsorship&message=%E2%9D%A4&logo=GitHub&color=bf3889)](https://github.com/sponsors/EarthAsylum)

<details><summary>Document Header</summary>

Plugin URI:         https://eacDoojigger.earthasylum.com/  
Author:             [EarthAsylum Consulting](https://www.earthasylum.com)  
Last Updated:       05-Sep-2026  
Contributors:           [earthasylum](https://github.com/earthasylum),[kevinburkholder](https://profiles.wordpress.org/kevinburkholder)  
Donate link:        https://github.com/sponsors/EarthAsylum  
Requires EAC:       3.3  
WordPress URI:      https://wordpress.org/plugins/search/earthasylum/  
GitHub URI:         https://github.com/EarthAsylum/docs.eacDoojigger/wiki/  

</details>

> {eac}Doojigger Security Extension.

### Description

The Security Extension of {eac}Doojigger enables general security options, Server-Side CORS (Cross-Origin Resource Sharing), and Risk Assessment tools providing a general-purpose and easy to use "firewall" to your WordPress site.

- - -

#### Security Settings
 
`Change Login URI`  
Security by obscurity: Change the name of the well-known 'wp-login'. Users must login at this url before accessing the WordPress dashboard.

`Add Secure Nonce`  
Add and verify a hidden 'number-used-once' security token to the login/reset forms to block malicious attacks.

`Password Policy`  
Password policies for user profiles (enforce strong passwords).

`Account Login Attempts`  
Lock the user account after n login attempts (0 = unlimited).

`Account Lock Time`  
Lock the user account for n minutes after failed login.

`Disable File Changes`  
WordPress supports online editing of theme and plugin code as well as automated core, theme, and plugin updates. These options disable editiing and file modifications.
Disable file changes for everyday operation and enable when applying updates.

`Disable REST Requests`  
REST (REpresentational State Transfer) API (Application Program Interface) - This option hides API index lists and may disable WP Core API URLS, un-authenticated requests, or all REST API URLs. Additionally, JSON requests to non-api URLs (often used in attacks) can be blocked.

`Disable XML-RPC`  
XML (eXtensible Markup Language) RPC (Remote Procedure Call) - XML-RPC may be used to attempt unauthorized access or to overload the site in a DDoS attack. Disable if XML-RPC is not needed.

`Disable RSS/ATOM Feeds`  
RSS/ATOM URLs may be used to attempt unauthorized access or to overload the site in a DDoS attack. Disable if RSS/ATOM feeds are not needed.

`Disable oEmbed exchange`  
oEmbed is a format for allowing an embedded representation of a URL on third party sites.

`Require HTTP Headers`  
Require the presence of an HTTP header in all requests. If your web site is behind a CDN or proxy (e.g. CloudFlare), you may be able to use a CDN-specific (or custom) http header and verify its existance to block any attempt to bypass the CDN. You may enter the header name or header:value to validate a specific value.

`Block HTTP Headers`  
Many bots or suspicious browsers include detectable http headers. Use this list to look for and block requests with any of these headers. You may enter the header name or header:value to block a specific value.

`Disable Site URIs`  
Certain site URIs should be unavailable or may present a security concern. This option allows you to block access to those URIs. Enter URIs, 1 per line, starting with '/'. For example '/category/name/' or just '/category'

`Block IP Addresses`  
Block specific IP addresses or host/referrer names. Enter addresses or subnets 1 per line.

    192.168.100.1 or 192.168.100.0/16  
    2001:0db8:85a3:08d3:1319:8a2e:0370:7334  
    maliciousdomain.com  

`Global Cookie Flags`  

| Cookie Flag       | Description   |
| ---               | ---           |
| HTTP Only         | Refuses access to cookies from JavaScript. This setting prevents cookies snatched by a JavaScript injection. |
| Secure (SSL)      | Allows access to cookies only when using HTTPS. If the website is only accessible via HTTPS, this should be enabled. |
| SameSite (strict) | Cookies will only be sent in a first-party context and not be sent along with requests initiated by third party websites. |

`Cookies to Exclude`  
Exclude these cookies when applying flags. Cookies may need to be accessable from the browser as well as the server, or with both http and https, or by 3rd parties (often for tracking).

`WP Heartbeat Time`  
Although not a security concern, WordPress pings the server every 15 to 60 seconds. This option can be used to slow it down and lessen resource usage.

`Disable Front-End Heartbeat`  
Often the WordPress heartbeat ping is not needed on the site's public front-end. It can be disabled here but may be required by WordPress scheduled tasks or certain plugins and themes.

- - -

#### Server Side CORS

Cross-origin resource sharing (CORS) is a security mechanism that allows a web page to access resources from a different domain than the one that served the page.

`CORS Options`  
These options implement basic CORS security at the server level helping to prevent malicious activty from browser & non-browser sources.

`CORS Origin Whitelist`  
Allow API access from specific origin domains only. Enter origin URLs, 1 per line beginning with 'http://' or 'https://, or simply the ending domain name (e.g. 'http://api.trusted_domain.com' or '.trusted_domain.com').

`Allowed IP Addresses`  
Allow these IP addresses regardless of origin domain. Enter 1 IPv4 or IPv6 address or subnet (CIDR) per line.

`CORS Exempt URIs`  
Exclude site URIs from CORS security checks, allowing access from any origin. Enter URIs, 1 per line, beginning with /.

- - -

#### Content Security Assistant
 
Facilitates the creation of a comprehensive *Content Security Policy** (CSP) by adding a security nonce to script and style link tags.

`CSP Nonce`  
These options assist in building a CSP by adding a common, request-specific security nonce to source and in-line script tags and stylesheet link tags (excluding inline styles).

`CSP Action`  
Use the 'eacDoojigger_content_security_policy' action to apply the "Content-Security-Policy" header or the 'eacDoojigger_security_nonce' filter to retreive the security nonce value.

    add_action('eacDoojigger_content_security_policy',function($nonce) {  
        header("Content-Security-Policy: script-src 'nonce-{$nonce}';");  
    });  

- - -

#### Risk Assessment

Risk Assessment uses internal risk filters and optional RA provider extensions to obtain a risk level (0-100) based on IP address.

If more than one RA extension is enabled, each will be used, according to the 'Multiple RA Providers' setting, until a risk level is obtained.

`Risk Assessment Limit`  
Block access to the web site based on a risk assessment level of n or higher.

`Risk Assignment Threshold`  
Block access (and report) after an IP address has been tagged (internally) at least n times in a 12 hour period.

`Multiple RA Providers`    
*Divergent*: Check each RA until a risk assessment score is found, regardless of what that score is.  
*Convergent*: Check each RA until and unless the risk assessment score reaches or exceeds the risk assessment limit.  
*Average*: Sum the resulting scores of each RA and calculate the average of the scores.  

`Request Rate Limit`
Limit the number of requests from the same source over a 10 minute period, blocking access if exceeded for up to 12 hours.' This should be a number exceeding what would be considered normal for a human, but take into consideration legitimate scanning bots that may scan your entire site.

`Register Risk API`  
This API may be used to (externally) redirect high-risk requests to be blocked and reported.

    /wp-json/eacDoojigger/v1/register_fraud?score=nn  
    /wp-json/eacDoojigger/v1/register_threat?score=nn  
    /wp-json/eacDoojigger/v1/register_abuse?score=nn  
    /wp-json/eacDoojigger/v1/register_risk?score=nn  

`IP Block List`  
When an IP address is blocked, save it to a block list file (ip_block_list.conf) in your WordPress root folder. This file may be used by your server or router to block requests before reaching WordPress.

`Banned IP Addresses`  
Treat additional IP addresses as high-risk (banned).

`Clear IP Address`  
Clear/reset risk tracking for this IP address.

>   When an allow list file (ip_allow_list.conf) is found in your WordPress root folder, the content is read and parsed for allowed IP addresses, overriding the risk assessment.

##### RA (AbuseIPDB)

A project dedicated to helping combat abusive activity on the internet. This API utilizes the  AbuseIPDB database to block access based on the *abuse confidence level*.

`API Key`  
Your AbuseIPDB API Key enables IP abuse detection and reporting.

`Abuse Reporting`  
Report abuse attempts. File : create a CSV file that can be manually reviewed and uploaded. API : automatically transmit abuses through the AbuseIPDB API.

##### RA (FraudGuard)

A service designed to provide an easy way to validate usage by continuously collecting and analyzing real-time internet traffic. This API utilizes the FraudGuard database to block access based on the *fraud risk level*.

`API Username`  
Your FraudGuard username & password enables IP fraud detection.

`API Password`  
Your FraudGuard username & password enables IP fraud detection.

`Subscription Plan`  
Your plan information is used to determine the API version & features and to guide the rate limiting rules.

##### RA (IpGeoLocation)

IpGeoLocation provides geographical information about website visitors with any IPv4 or IPv6 address as well as a threat score with all paid plans. This API utilizes the IpGeoLocation database to block access based on the *threat score*.

`API Key`  
Your IpGeoLocation API Key enables IP threat detection.

`Subscription Plan`  
Your plan information is used to determine the API features and to guide the rate limiting rules.


### Screenshots

1. Security settings
![Security](https://swregistry.earthasylum.com/software-updates/eacdoojigger/assets/screenshot-4.png)
