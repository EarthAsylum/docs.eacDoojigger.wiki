## {eac}Doojigger - Multi-Site Support
[![EarthAsylum Consulting](https://img.shields.io/badge/EarthAsylum-Consulting-0?&labelColor=6e9882&color=707070)](https://earthasylum.com/)
[![WordPress](https://img.shields.io/badge/WordPress-Plugins-grey?logo=wordpress&labelColor=blue)](https://wordpress.org/plugins/search/EarthAsylum/)
[![eacDoojigger](https://img.shields.io/badge/Requires-%7Beac%7DDoojigger-da821d)](https://eacDoojigger.earthasylum.com/)
[![Sponsorship](https://img.shields.io/static/v1?label=Sponsorship&message=%E2%9D%A4&logo=GitHub&color=bf3889)](https://github.com/sponsors/EarthAsylum)

<details><summary>Document Header</summary>

Plugin URI:         https://eacDoojigger.earthasylum.com/  
Author:             [EarthAsylum Consulting](https://www.earthasylum.com)  
Last Updated:       15-Sep-2026  
Contributors:           [earthasylum](https://github.com/earthasylum),[kevinburkholder](https://profiles.wordpress.org/kevinburkholder)  
Donate link:        https://github.com/sponsors/EarthAsylum  
Requires EAC:       3.3  
WordPress URI:      https://wordpress.org/plugins/search/earthasylum/  
GitHub URI:         https://github.com/EarthAsylum/docs.eacDoojigger/wiki/  

</details>

> {eac}Doojigger is well aware of multi-site/network environments where only a network administrator may install plugins and plugins may be *network-activated* (enabled for all sites) or *site-activated* (enabled for/by individual sites within the network).

### Description

>   A multisite network is a collection of sites that all share the same WordPress installation core files. They can also share plugins and themes. The individual sites in the network are virtual sites in the sense that they do not have their own directories on your server, although they do have separate directories for media uploads within the shared installation, and they do have separate tables in the database.

{eac}Doojigger manages installation, activation, deactivation and un-installing properly based on the type of installation and activation. For example, when an Doojigger plugin is *network-activated*, it is activated on all sites in the network. When un-installed, it is un-installed from all sites. When installed by the network administrator but not *network activated*, each site administrator may properly activate or de-activate the plugin.

{eac}Doojigger distinguishes between a plugin being *network-installed* versus *network-activated*, and its option/transient methods behave accordingly — deliberately diverging from WordPress's own defaults, where `*_network_option()` and `*_site_option()` fall back to single-site behavior without checking activation type.

In short:

- `$this->add_option()` — site-only, always.
- `$this->add_network_option()` — only takes effect when network-activated; otherwise a no-op.
- `$this->add_site_option()` — site-scoped normally, but automatically becomes network-wide when the plugin is network-activated.

WordPress does not check (nor should it) for the type of plugin *activation* (network wide vs. individual site).

If you manage plugins across a multi-site network — some sites opting in, others not — this gives you option and transient behavior that matches actual activation state without extra code on your part.

To illustrate these differences, if we run this code:

    \add_option('my_test_option','my test');
    \add_network_option(null,'my_test_option','my network test');

    $this->add_option('my_test_option','my test');
    $this->add_network_option('my_test_option','my network test');

We get this...

| 'get' option                  | Single site installation  | Site activated        | Network activated |
| ---                           | ---                       | ---                   | --- |
| `get_option()`                | 'my network test'         | 'my test'             | 'my test' |
| `get_network_option()`        | 'my network test'         | 'my network test'     | 'my network test' |
| `get_site_option()`           | 'my network test'         | 'my network test'     | 'my network test' |
| `$this->get_option()`         | 'my test'                 | 'my test'             | 'my test' |
| `$this->get_network_option()` | false                     | false                 | 'my network test' |
| `$this->get_site_option()`    | 'my test'                 | 'my test'             | 'my network test' |

Add this code:

    \add_site_option('my_test_option','my site test');
    $this->add_site_option('my_test_option','my site test');

And we get this...

| 'get' option                  | Single site installation  | Site activated        | Network activated |
| ---                           | ---                       | ---                   | --- |
| `get_option()`                | 'my site test'            | 'my test'             | 'my test' |
| `get_network_option()`        | 'my site test'            | 'my site test'        | 'my site test' |
| `get_site_option()`           | 'my site test'            | 'my site test'        | 'my site test' |
| `$this->get_option()`         | 'my site test'            | 'my test'             | 'my test' |
| `$this->get_network_option()` | false                     | false                 | 'my site test' |
| `$this->get_site_option()`    | 'my site test'            | 'my site test'        | 'my site test' |

#### Network Related Methods

| Method Name                                               | Description |
| -----------                                               | ----------- |
| `$this->is_network_enabled()`                             | Returns true if plugin is network-enabled |
| `$this->forEachNetworkSite( $callback, ...$arguments )`   | Execute $callback on each active site in a network |
| `$this->switch_to_blog( $new_blog_id )`                   | Switch the current WordPress blog |
| `$this->restore_current_blog()`                           | Restore the current blog, after calling switch_to_blog() |

\* *use `$this->is_network_enabled()` to determine if the plugin is network activated. Extensions may use `$this->is_network_enabled()` to determine if the extension is enabled at the network level or `$this->plugin->is_network_enabled()` to determine if the plugin is network activated.*

*Using `$this->switch_to_blog()` and `$this->restore_current_blog()` over the corresponding WordPress functions ensures that options are correctly saved and loaded for the switched-from/to blogs.*

#### Administrator Settings

The __network__ attribute of *administrator option fields* can be used on multisite installations to share or limit options across the network of sites, giving the network administrator the ability to set required/minimum/maximum values that ensure proper settings by site administrators.

This field attribute can be set to: 'override', 'merge', 'minimum', or 'maximum' to control how a network option value limits a site value.

See [Administrator Options and Settings - Option Meta Data](https://eacDoojigger.earthasylum.com/options/#meta-data)

== More Information ==

{eac}Doojigger should be Network Activated on multi-site installations. Individual extensions and options may be configured on each site.
