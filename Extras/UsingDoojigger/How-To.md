## {eac}Doojigger - How To...  
[![EarthAsylum Consulting](https://img.shields.io/badge/EarthAsylum-Consulting-0?&labelColor=6e9882&color=707070)](https://earthasylum.com/)
[![WordPress](https://img.shields.io/badge/WordPress-Plugins-grey?logo=wordpress&labelColor=blue)](https://wordpress.org/plugins/search/EarthAsylum/)
[![eacDoojigger](https://img.shields.io/badge/Requires-%7Beac%7DDoojigger-da821d)](https://eacDoojigger.earthasylum.com/)
[![Sponsorship](https://img.shields.io/static/v1?label=Sponsorship&message=%E2%9D%A4&logo=GitHub&color=bf3889)](https://github.com/sponsors/EarthAsylum)

<details><summary>Document Header</summary>

Plugin URI:         https://eacDoojigger.earthasylum.com/  
Author:             [EarthAsylum Consulting](https://www.earthasylum.com)  
Last Updated:       12-Dec-2026  
Contributors:           [earthasylum](https://github.com/earthasylum),[kevinburkholder](https://profiles.wordpress.org/kevinburkholder)  
Donate link:        https://github.com/sponsors/EarthAsylum  
Requires EAC:       3.1.2  
WordPress URI:      https://wordpress.org/plugins/search/earthasylum/  
GitHub URI:         https://github.com/EarthAsylum/docs.eacDoojigger/wiki/  

</details>

> Using the methods, filters, and actions provided by {eac}Doojigger.

### How To...

#### Table of Contents

+   [Doojigger Definitions](#definitions)
    +   Doojiggers, Doolollys, Doohickeys, and Doodads

+   [About the {eac}Doojigger File System Extension](How-To-(file-system-extension))
    +   Access the WordPress file system via FTP/SSH with secure, compatible file permissions.

+   [Using the {eac}Doojigger Installer](How-To-(eacdoojigger-installer))
    +   Install a Must-Use plugin file, theme file, or other file using the WP_Filesystem API.

+   [Implementing and Using Advanced Mode](How-To-(using-advanced-mode))
    +   Using {eac}Doojigger's "Advanced Mode" to control options and features.

+   [Set Cookies Using The WP Consent API](How-To-(wp-consent-api-and-cookies))
    + {eac}Doojigger supports the _WP Consent API_ plugin with a `set_cookie()` method.
    
+   [Use Debugging Logger Methods](How-To-(debugging-logger-methods))
    +   Using the {eac}Doojigger debugging log methods.

+   [Manage Recurring Events](How-To-(recurring-events)) used with WP-CRON
    +   Defining intervals, scheduling events, triggering tasks.

+   [Using administrator option field methods](How-To-(administrator-option-field-methods))
    +   Add input fields and contextual help to your custom screens.

+   [Clone an {eac}Doojigger Extension](How-To-(clone-an-eacdoojigger-extension))
    +   Use an {eac}Doojigger extension in your derivative plugin (myAwesomPlugin).

+   [Using Conditional Traits in PHP](How-To-(conditional-traits-in-php))
    +    Conditionally load backend (or frontend) code using traits.


#### Definitions

_doojigger_ (n)
1. Something unspecified whose name is either forgotten or not known.
2. *A plugin built on {eac}Doojigger (including {eac}Doojigger itself)*

_doololly_ (n)
1. Any nameless small object, typically some form of gadget.
2. *A drop-in module added to a Doojigger plugin*

_doohickey_ (n)
1. A thing (used in a vague way to refer to something whose name one does not know or cannot recall).
2. *A Doololly packaged as its own standalone add-on plugin*

_doodad_ (n)
1. Something, especially a small device or part, whose name is unknown or forgotten.
2. *A shared helper or trait included with a Doojigger or Doololly*


- - -
