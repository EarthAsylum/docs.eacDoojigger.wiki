## {eac}Doojigger - How To: Re-Install WordPress Plugins
[![EarthAsylum Consulting](https://img.shields.io/badge/EarthAsylum-Consulting-0?&labelColor=6e9882&color=707070)](https://earthasylum.com/)
[![WordPress](https://img.shields.io/badge/WordPress-Plugins-grey?logo=wordpress&labelColor=blue)](https://wordpress.org/plugins/search/EarthAsylum/)
[![eacDoojigger](https://img.shields.io/badge/Requires-%7Beac%7DDoojigger-da821d)](https://eacDoojigger.earthasylum.com/)
[![Sponsorship](https://img.shields.io/static/v1?label=Sponsorship&message=%E2%9D%A4&logo=GitHub&color=bf3889)](https://github.com/sponsors/EarthAsylum)

<details><summary>Document Header</summary>

Plugin URI:         https://eacDoojigger.earthasylum.com/  
Author:             [EarthAsylum Consulting](https://www.earthasylum.com)  
Last Updated:       02-Sep-2026  
Contributors:           [earthasylum](https://github.com/earthasylum),[kevinburkholder](https://profiles.wordpress.org/kevinburkholder)  
Donate link:        https://github.com/sponsors/EarthAsylum  
Requires EAC:       3.3.0  
WordPress URI:      https://wordpress.org/plugins/search/earthasylum/  
GitHub URI:         https://github.com/EarthAsylum/docs.eacDoojigger/wiki/  

</details>

>   Provides the ability to re-install {eac}Doojigger from the `Tools` tab or any/all plugins from the `Plugins` page.


### Plugin Reinstall

This extension provides the ability to reinstall a plugin by using the last update results provided by WordPress and changing it from "no updates" to "new update" so that the installation can be run again from the Plugins or Updates page.

For the average WordPress administrator this isn't of much use, but for developers and experimenters, this becomes a very useful tool.

With the typical WordPress hosted plugins, activating a re-install will most assuredly re-install the same version of the plugin from the same repository source.

However, with plugins hosted external to the WordPress repository, there is no assurance. The installation will be invoked using the same source url as the original install but the plugin at that source may have been changed or may not even exist anymore. More than likely, vendors retain their releases as they were at release time and the re-install should be fine, but be cautious.

Where you see the `Trigger Reinstall` link, the icon before it will be a lighter blue for external sources, a darker blue for the WP repository. Pointing to the icon should reveal 'From WP Repository' or 'From External Source'.

#### {eac}Doojigger &rarr; Tools  

![{eac}Doojigger -> Tools](https://swregistry.earthasylum.com/software-updates/eacdoojigger/assets/screenshot-2.png)

This functionality came from my frequent need, while developing plugins and extensions, to re-install from my Github repository. So, the first button/link we see in the "Reinstall Plugin(s)" section, is the `Trigger Reinstall`. 

![Reinstall Plugins](https://swregistry.earthasylum.com/software-updates/eacdoojigger/assets/reinstall_plugins.png)

Clicking this button will set the "new update" for {eac}Doojigger and take you to the WordPress Updates page, where you should see the option to update {eac}Doojigger.

![Update Plugins](https://swregistry.earthasylum.com/software-updates/eacdoojigger/assets/update_plugins.png)

The second button, `Enable for All Plugins`, adds a `Trigger Reinstall` link on the Plugins page (beneath the `Enable auto-updates` link) to all eligible plugins listed on the page. 

![Plugins Trigger](https://swregistry.earthasylum.com/software-updates/eacdoojigger/assets/plugins_trigger.png)

Clicking the link sets the "new update" for the given plugin and reloads the Plugins page, where you should see the option to update the given plugin.

![Plugins Update](https://swregistry.earthasylum.com/software-updates/eacdoojigger/assets/plugins_update.png)

- - -
