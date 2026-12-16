## {eac}Doojigger - Administrator Options and Settings  
[![EarthAsylum Consulting](https://img.shields.io/badge/EarthAsylum-Consulting-0?&labelColor=6e9882&color=707070)](https://earthasylum.com/)
[![WordPress](https://img.shields.io/badge/WordPress-Plugins-grey?logo=wordpress&labelColor=blue)](https://wordpress.org/plugins/search/EarthAsylum/)
[![eacDoojigger](https://img.shields.io/badge/Requires-%7Beac%7DDoojigger-da821d)](https://eacDoojigger.earthasylum.com/)
[![Sponsorship](https://img.shields.io/static/v1?label=Sponsorship&message=%E2%9D%A4&logo=GitHub&color=bf3889)](https://github.com/sponsors/EarthAsylum)

<details><summary>Document Header</summary>

Plugin URI:         https://eacDoojigger.earthasylum.com/  
Author:             [EarthAsylum Consulting](https://www.earthasylum.com)  
Last Updated:       16-Dec-2026  
Contributors:           [earthasylum](https://github.com/earthasylum),[kevinburkholder](https://profiles.wordpress.org/kevinburkholder)  
Donate link:        https://github.com/sponsors/EarthAsylum  
Requires EAC:       3.4  
WordPress URI:      https://wordpress.org/plugins/search/earthasylum/  
GitHub URI:         https://github.com/EarthAsylum/docs.eacDoojigger/wiki/  

</details>

> Defining options (settings) in WordPress Administration used by {eac}Doojigger, derivative plugins, and extensions.

### Description

#### Summary

Options are an important part of any plugin or extension when you need to provide the administrator with the ability to set or choose some variable or alternative in your plugin.

{eac}Doojigger makes it easy to add options to the plugin's administrator settings screen.

+   [Registering Options](#registering-options)
+   [Option Meta Data](#meta-data)
+   [Option Filters and Actions](#filters-and-actions)
+   [Option Validation](#validation)

>   To use these options and method on other administrator screens, such as custom posts or taxonomies, see [Using {eac}Doojigger: Using administrator option field methods](https://eacdoojigger.earthasylum.com/using-doojigger/#how-to...)


#### Registering Options

First, when defining options, they must be registered with the base plugin.

For a 'Doojigger' (derivative) plugin, this is done with:

    $this->registerPluginOptions( {option_group}, {option_meta} );

or

    $this->registerNetworkOptions( {option_group}, {option_meta} );

registerPluginOptions() is used for site administrator options while registerNetworkOptions() is used for network (multi-site) administrator options.

For network (multi-site) installations, both may be used; options registered with `$this->registerNetworkOptions()` are available only on the network admin page; options registered with `$this->registerPluginOptions()` are available on the individual site admin page.

You may use `$this->get_network_option()` or `$this->is_network_option()` to access network options from the individual sites. On single-site installations, `$this->registerNetworkOptions()` does nothing. `$this->get_network_option()` returns null and `$this->is_network_option()` returns false.

*{option_group}* is the group name under which the options will appear. {eac}Doojigger uses 'plugin_settings' for site options and 'network_settings' for network options.

*{option_group}* may also be an array with 2 values. The first being the group name as above, the second being the name of a tab you wish the options to appear on. The default tab is "General".

    $this->registerPluginOptions( [ 'plugin_settings' , 'general' ], {option_meta} );

*{option_meta}* is an array of options (fields) to be added/registered (see below).


For a 'Doololly' (extension), the following methods may be used, using the same format as above.

In the extension's `__construct()` or `initialize()` method, the extension must register itself with the base plugin. In doing so, it can also register options using:

    $this->registerExtension( {option_group}, {option_meta} );

Where {option_group} is typically the short class name (`$this->className`)

If, after registering, the extension needs to add additional options, it can do so using:

    $this->registerExtensionOptions( {option_group}, {option_meta} );

This can be done in the `__construct()`, the `initialize()`, or the `addActionsAndFilters()` method.


**Version 6.7+ of WordPress**

WordPress version 6.7 introduced an integrity check on language translations that emitted a notice if a translation is attempted too early in the load process (`Function_load_textdomain_just_in_time was called incorrectly`). The above `register` methods attempt to translate some of the parameters passed and would thus trigger the WordPress translation notice.

__Optimizing Option Registration__

It is rare that plugin or extension options are needed anywhere but within the plugin's administrator settings page. The preferred method to register your settings is to use the just-in-time `options_settings_page` *action*, within the `admin_init` *action*, that is fired right before rendering the settings html page.

    public function initialize()
    {
		if ( ! parent::initialize() ) return; // disabled

        add_action('admin_init', function()
        {
            // register the extension
            $this->registerExtension( [$this->className, {admin_tab_name}] );
            // add extension options when needed
            $this->add_action( "options_settings_page", array($this, 'admin_options_settings') );
        });
    }

    public function admin_settings_page()
    {
        // register the extension options
        $this->registerExtensionOptions( [ 'plugin_settings' , 'general' ], {option_meta} );
    }


### Meta Data

The {option_meta} array mentioned above is an array of arrays defining options/settings (fields) that can be updated from the plugin's 'settings' page.
+   Each option name is automatically prefixed with the plugin name (i.e. 'eacDoojigger' or 'myAwesomePlugin').
+   Option names must be unique across the plugin and all extensions.
+   Each option is an array of attributes defining and giving function to the option.

An option is defined as:
```txt  
'my_option_name'   => array(
            'type'          =>  'type: {input type}'
            'label'         =>  'label: {field label}'
            'title'         =>  'title: information text/html to be displayed'
            'before'        =>  'before: text/html to be displayed before field'
            'options'       =>  array({option,...})
            'default'       =>  'default: {default option or value}'
            'after'         =>  'after: text/html to be displayed after field'
            'info'          =>  'info: Information/instructions',
            'tooltip'       =>  Information/instructions provided as tooltip popup
            'help'          =>  contextual help
            'attributes'    =>  html attributes array ['name="value", name="value"']
            'class'         =>  css class name(s) (added to attributes)
            'style'         =>  css style declaration(s) (added to attributes)
            'encrypt'       =>  true
            'sanitize'      =>  callable function to override internal sanitization
            'validate'      =>  callable function to validate after sanitizing
            'filter'        =>  array passed to PHP filter_var [filter_type, options]
            'script'        =>  inline javascript added after field.
            'advanced'      =>  true - limit access only when in advanced mode.
			'network'		=>  true|override|merge|max(imum)|min(imum) = network option overrides/merges site option
			'when'			=>  (expression) - include field only when expression evaluates to true
    ),
```

The option array is registered as:

    $this->registerPluginOptions( [ 'plugin_settings' , 'general' ],
        [
            $array_of_option
        ]
    );

*my_option_name screen shot*

![option_name screen shot](https://swregistry.earthasylum.com/software-updates/eacdoojigger/assets/my_option.png)

__Option *name*__

The option *name* may be any valid name passed to the WordPress option methods.
If the name is prefixed with '_', '-', or '.' it will not be saved to the database. This is most useful for button or display options.

__Attribute: *type*__

The option *type* attribute can be any html input type (text, textarea, select, checkbox, radio, etc.). As well as:
+   `codeedit-js`, `codeedit-html`, `codeedit-css`, `codeedit-php`
    +   These types invoke the code editor in a textarea field.
    +   *You must ensure proper [validation](#validation) and use of the submitted values for these field types.*
+   `html`
    +   invokes the WordPress HTML editor using timymce and quickedit.
    +   supports a `wp_editor` array to override the wp_editor settings.
+   `help`
    +   Adds [contextual help](/contextual-help/) to the help screen for the screen-section (option_group) as opposed to field-level help.
    +   Uses `label` and `help` options. Ex: `'help'=>'<details><summary>[title]</summary>...</details>'`
+   `switch`
    +   A single checkbox field, displayed as a toggle switch.
+   `display`
    +   a custom display field which will transform none-scalar values.
+   `disabled`
    +   a disabled text field.
+   `readonly`
    +   a disabled text field that can be enabled by double-clicking.
+   `custom`
    +   a custom input field defined and processed by your filter code.

__Attribute: *label*__

The *label* attribute is used as the html `<label>` value displayed in the left column.

__Attribute: *title*__

The *title* attribute is displayed as a `<blockquote>` above the field.

__Attribute: *before*__

The *before* attribute is displayed immediately before the input field.

__Attribute: *options*__

The *options* attribute is a list or array of options and values used in select, checkbox, and radio fields.

__Attribute: *default*__

The *default* value for the option (when the option is not yet set in the database table). May be a single string or an array (for checkbox options).

__Attribute: *after*__

The *after* attribute is displayed immediately after the input field.

__Attribute: *info*__

The *info* attribute is displayed as a `<cite>` below the field or as a popup tooltip.

__Attribute: *tooltip*__

The *tooltip* attribute is displayed as a hover popup to the right of the field. If not set or set to true, the value of the *info* option is used (provided the value doesn't change when processed through wp_kses) and *info* is removed.

__Attribute: *help*__

The *help* attribute is used for field-level [contextual help](/contextual-help/). If absent, *title* & *info* (*default* & *info* for *help* fields) are used. 

__Attribute: *attributes*__

The *attributes* values are passed to the input field as name=value attributes.

    'attributes' => ['min="0"', 'max="10"','step="1"'],

__Attribute: *class*__

The *class* value is a string of CSS/DOM class names passed to the input field.

__Attribute: *style*__

The *style* value is a string of CSS style declarations passed to the input field.

__Attribute: *encrypt*__

The *encrypt* attribute (when truthy) causes the value to be encrypted before being stored in the database. When retrieving the option, use `$this->get_option_decrypt(...);`

__Attribute: *sanitize*__

The *sanitize* attribute may be used to override the internal sanitization methods with your own function or to bypass sanitization (if set to false). If the value returned from the sanitize method is different from the value posted, a notification is presented to the user and the value is reverted to the prior value (or null).

    'sanitize' => [ $this,'sanitize_callback' ],

__Attribute: *validate*__

The *validate* attribute may be used to further validate the option value after sanitization. Unlike 'sanitize', may alter the value without consequence.

    'validate' => [ $this,'validate_callback' ],

__Attribute: *filter*__

The *filter* attribute uses the [PHP `filter_var()`](https://www.php.net/manual/en/function.filter-var.php) function and may be used to add an additional filter to sanitize or validate the option value when submitted. To use a custom callback, set *filter* to: `[ FILTER_CALLBACK, ['options'=>'callback_method'] ]`.

    'filter' => [ FILTER_CALLBACK, ['options'=>[$this,'filter_callback']] ],

__Attribute: *script*__

Because script tags will be filtered out of other options, this attribute may be used to add in-line javascript code for the input field.

__Attribute: *advanced*__

The "advanced" attribute may be set to true (or a custom value) to limit access based on the current *Advanced Mode* toggle. See [Implementing and Using Advanced Mode](https://eacdoojigger.earthasylum.com/how-to/#implementing-and-using-advanced-mode)

__Attribute: *when*__

The "when" attribute allows for an expression that evaluates to true or false. When false, the entire field is suppressed from the options form.

    'when' => (!is_multisite() || is_network_admin()),

__Attribute: *network*__

The *network* attribute can be used on multisite installations to share or limit options across the network of sites, giving the network administrator the ability to set required/minimum/maximum values. The attribute may have the following values:

+   `'network' => true`
When set by the network administrator, the value(s) set are used by each site in the network. The field is shown but always disabled on network sites. *Site administrators cannot set this option.*
+   `'network' => 'override'`
When set by the network administrator, the value(s) set are used by each site in the network. The field is shown but only disabled on network sites when there is a value set by the network administrator. *Site administrators can only set this option if the network administrator has not.*
+   `'network' => 'merge'`
The values set by the network administrator are merged with the value set by the site administrator. *Site administrators cannot disable or remove values set by the network administrator.*
+   `'network' => 'minimum' // or 'min'`
Uses the minimum value set by the network administrator or site administrator. *Site administrators cannot set a value greater than that set by the network administrator.*
+   `'network' => 'maximum' // or 'max'`
Uses the maximum value set by the network administrator or site administrator. *Site administrators cannot set a value less than that set by the network administrator.*
    
When set, a small network icon is shown at the far right of the field with a tooltip indicating the network option.

__Other Values__

*width* and *height* may also be set to control the width (columns) of a field and/or the height (rows) of a textarea field.

---

\* Meta replacement

+   Several options can insert other option values by including the option name in brackets:
+   [type],[label],[default],[title],[before],[after],[info],[tooltip],[help],[value]
+   Ex: `'help'=>'[title]<p>[info]</p>'`

\* `options` and `attributes` values may be coded in several formats:

1.  as a single string (with multiple attributes)
    +   `"Option1 Option2"` or `"Option1='v1' Option2='v2'"`
    +   `"placeholder='First Name'"` or `"min='0' max='12' step='1'"`.
2.  as an array of strings
    +   `["Option1='v1'", "Option2='v2'"]`
    +   `["placeholder='First Name'"]` or `["min='0'", "max='12'", "step='1'"]`.
3.  as a name=>value array
    +   `['Option1'=>'v1', 'Option2'=>'v2']`
    +   `['placeholder'=>'First Name']` or `['min'=>'0', 'max'=>'12', 'step'=>'1']`.
4.  as an array of arrays
    +   `[ ['Option1'=>'v1'], ['Option2'=>'v2'] ]`
    +   `[ ['placeholder'=>'First Name'] ]` or `[ ['min'=>'0'], ['max'=>'12'], ['step'=>'1'] ]`.

> Uses `$this->parseAttributes()` to parse options and attributes using `SimpleXMLElement()` to return an associative (name=>value) array; option and attribute strings *must* be quoted.

__File Upload__

> When using `'type' => 'file'` to upload a file, the default sanitation method uploads the file and processes it through `wp_handle_upload()`, placing the file in your `uploads` folder and returning the array from [wp_handle_upload](https://developer.wordpress.org/reference/functions/wp_handle_upload/) as the option value. You may further process the file via the `options_form_post_{option_name}` filter or your `validate` callback.

*See the 'myOptionsTest' plugin included in the 'Extras' folder for a complete example of all input types.*


### Filters and Actions

Three __filters__ are available for all option fields.

1) The first, to process the input field meta data.

The filter name is `options_field_meta_{option_name}`. It takes 2 arguments:
+   $metaData - the option meta data/field definition.
+   $currentValue - the current field value (or null).

Your filter must return the meta data array of the field.

    $this->add_filter( 'options_field_meta_my_option_name', array($this, 'field_meta_my_option_name'), 10, 4 );

    public function field_meta_my_option_name($metaData, $currentValue)
    {
        return $metaData;
    }

2) The second, to modify the definition of the input field (the input html):

The filter name is `options_form_input_{option_name}`. It takes 4 arguments:
+   $html - the current/default html for the field.
+   $fieldName - the field/option name.
+   $metaData - the option meta data/field definition.
+   $currentValue - the current field value (or null).

Your filter must return the html to display the field.

    $this->add_filter( 'options_form_input_my_option_name', array($this, 'form_input_my_option_name'), 10, 4 );

    public function form_input_my_option_name($html, $fieldName, $metaData, $currentValue)
    {
        $html = "<input ... />";
        return $html;
    }

3) The third, to process the posted value when submitted:

The filter name is `options_form_post_{option_name}`. It takes 4 arguments:
+   $value - the submitted value of the field.
+   $fieldName - the field/option name.
+   $metaData - the option meta data/field definition.
+   $priorValue - the prior field value (or null).

Your filter must return the value of the field.

    $this->add_filter( 'options_form_post_my_option_name', array($this, 'form_post_my_option_name'), 10, 4 );

    public function form_post_my_option_name($value, $fieldName, $metaData, $priorValue)
    {
        return $value;
    }

*Notes*

>   +   `custom` input fields *must* use these filters to define the input html and to validate & sanitize the posted value.
>   +   The third, `options_form_post_{option_name}` filter is useful for other field types, such as buttons, to perform an action when submitted.
>   +   See also [Option Validation](#option-validation) (`sanitize_option` filter)


Two __actions__ are available when the options form is created. 

1) The first, at the beginning of the form, immediately before the `<form>` tag.

The action name is `options_settings_form`. It passes no arguments:

2) The second, at the end of the form, immediately after the `</form>` tag.

The action name is `options_settings_page_footer`. It passes no arguments:

One __action__ is available when the options form is posted. 

1) Fired after all posted fields have been processed and updated.

The action name is `options_form_post`. It passes 1 argument:
+   $postArray - an associative array with the keys being the names of the field/option and the array being the option meta data. Two elements are added to that array:
    +   priorValue - the prior field value.
    +   postValue - the submitted value of the field.

Actions have no return value.

    $this->add_action( 'options_form_post', array($this, 'my_options_form_post') );

    public function my_options_form_post($postArray)
    {
        foreach ($postArray as $fieldName => $metaData)
        {
            if ($metaData['postValue'] != $metaData['priorValue'])
            {
                echo "<p>{$fieldName} has changed from {$metaData['priorValue']} to {$metaData['postValue']}</p>";
            }
        }
    }


### Validation

When options are saved (posted) from the WordPress administration screen, each value is sanitized and validated (where possible). Checkbox, radio, and select fields have known possible values; values submitted are validated to those known values. Other option values are properly sanitized through WordPress or PHP sanitization helpers according to the option's html input type. Any value that fails sanitization is restored to its previous value. All values are sanitized for safety but may not be validated to specific needs.

>   It is your responsibility to [sanitize](https://developer.wordpress.org/plugins/security/securing-input/) and [validate](https://developer.wordpress.org/plugins/security/data-validation/) any user input values according to [WordPress standards](https://codex.wordpress.org/Validating_Sanitizing_and_Escaping_User_Data) and your specific requirements. Do not rely on the browser or JavaScript to validate critical values.

To provide custom validation and sanitization, you may use the aforementioned `sanitize` and/or `validate` option or the `options_form_post_{option_name}` filter. All take the same arguments and must return the sanitized/validated value.

    $this->add_filter( 'options_form_post_my_option_name', array($this, 'sanitize_my_option_name'), 10, 4 );

    public function sanitize_my_option_name($value, $fieldName, $metaData, $priorValue)
    {
        // sanitize the value, e.g.
        $value = sanitize_title_with_dashes($value);
        // further validation here
        return $value;
    }

Or you may use the sanitization filter that all option values are passed through. Like the `options_form_post_{option_name}` filter, the `sanitize_option` filter takes 4 arguments:
+   $value - the submitted value of the field.
+   $fieldName - the field/option name.
+   $metaData - the option meta data/field definition.
+   $priorValue - the prior field value (or null).

Your filter must return the value of the field.

    $this->add_filter( 'sanitize_option', array($this, 'my_sanitize_option'), 10, 4 );

    public function my_sanitize_option($value, $fieldName, $metaData, $priorValue)
    {
        switch ($fieldName)
        {
            case 'my_option_name':
                // sanitize the value, e.g.
                $value = sanitize_title_with_dashes($value);
                // further validation here
                break;
        }
        return $value;
    }

>   Use caution with `codeedit`, `html`, and `custom` field types. `codeedit` and `html` fields are passed only through the `wp_kses()` function and cannot be further sanitized automatically. `custom` fields are not processed at all other than by the filter(s) *you* provide. *You must ensure proper use of the submitted values for these field types.*

__Error Notification__

You may use these convenience methods to notify the user of any validation errors:

    $this->add_option_error( string $optionName, string $message )
    $this->add_option_warning( string $optionName, string $message )
    $this->add_option_info( string $optionName, string $message )
    $this->add_option_success( string $optionName, string $message )

These methods use a short-lived transient so that messages may survive a page reload.

### Examples

**Plugins must register any options with:**

    $this->registerPluginOptions( [ 'plugin_settings' , 'general' ],
        [
            'my_option_name'   => array(
                            'type'          =>  'type: {input type}',
                            'label'         =>  'label: {field label}',
                            'title'         =>  'title: information text/html to be displayed',
                            'options'       =>  array({option,...}),
                            'default'       =>  'default: {default option or value}',
                            'info'          =>  'info: Information/instructions',
                            'attributes'    =>  html attributes array ['name="value", name="value"']
                    ),
        ]
    );

**Plugins should use the `options_settings_page` action**

    public function initialize()
    {
        $this->add_action( "options_settings_page", array($this, 'admin_settings_page') );
    }

    public function admin_settings_page()
    {
        $this->registerPluginOptions( [ 'plugin_settings' , 'general' ],
            [
                'my_option_name'   => array(
                                'type'          =>  'type: {input type}',
                                'label'         =>  'label: {field label}',
                                'title'         =>  'title: information text/html to be displayed',
                                'options'       =>  array({option,...}),
                                'default'       =>  'default: {default option or value}',
                                'info'          =>  'info: Information/instructions',
                                'attributes'    =>  html attributes array ['name="value", name="value"']
                        ),
            ]
        );
    }

**Extensions must register with:**

    $this->registerExtension( [ $this->className  , 'my_tab_name' ] );

**Extensions should use the `options_settings_page` action**

    public function initialize()
    {
        $this->registerExtension( [ $this->className  , 'my_tab_name' ] );
        $this->add_action( "options_settings_page", array($this, 'admin_settings_page') );
    }

    public function admin_settings_page()
    {
        $this->registerExtensionOptions( [ $this->className  , 'my_tab_name' ],
            [
                'my_option_name'   => array(
                                'type'          =>  'type: {input type}',
                                'label'         =>  'label: {field label}',
                                'title'         =>  'title: information text/html to be displayed',
                            //  'options'       =>  array({option,...}),
                                'default'       =>  'default: {default option or value}',
                                'info'          =>  'info: Information/instructions',
                            //  'attributes'    =>  html attributes array ['name="value", name="value"']
                        ),
            ]
        );
    }


**Example (myAwesomePlugin):**

    /* using pre-defined option fields (from standard_options trait) */
    $this->registerPluginOptions('plugin_settings',$this->standard_options(
        [
            'siteEnvironment',
            'adminSettingsMenu',
            'uninstallOptions',
            'backupOptions',
            'restoreOptions'
        ]
    ));

**Example (myAwesomeExtension):**

    $this->registerExtensionOptions( [ $this->className, 'Awesome Examples' ],
        [
            'my_option_name'    => array(
                                    'type'          =>  'type: {input type}',
                                    'label'         =>  'label: {field label}',
                                    'title'         =>  'title: information text/html to be displayed',
                                //  'options'       =>  array({option,...}),
                                    'default'       =>  'default: {default option or value}',
                                    'info'          =>  'info: Information/instructions',
                                //  'attributes'    =>  html attributes array ['name="value", name="value"']
                                ),
            'my_option_name_a'  => array(
                                    'type'          =>  'text',
                                    'label'         =>  "Short Label A",
                                    'info'          =>  "(text field) Instructions, description, etc."
                                ),
            'my_option_name_b'  => array(
                                    'type'          =>  'checkbox',
                                    'label'         =>  "Short Label B",
                                    'options'       =>  ['single','checkbox','options'],
                                    'default'       =>  ['single','checkbox','options'],
                                    'info'          =>  "(checkbox field) Instructions, description, etc."
                                ),
            'my_option_name_c'  => array(
                                    'type'          =>  'radio',
                                    'label'         =>  "Short Label C",
                                    'options'       =>  [ ['associated'=>'A'],['radio'=>'R'],['options'=>'O'] ],
                                    'default'       =>  'A',
                                    'info'          =>  "(radio field) Instructions, description, etc."
                                ),
        ]
    );


#### See Also

+   The [Screen Shots](#screenshots) for the output of these 2 examples.
+   [{eac}Doojigger Contextual Help](https://eacDoojigger.earthasylum.com/contextual-help/)
+   [Implementing and Using Advanced Mode](https://eacdoojigger.earthasylum.com/how-to/#implementing-and-using-advanced-mode)


### Screenshots

1. My Awesome Plugin with My Awesome Extension
![myAwesomeExtension](https://swregistry.earthasylum.com/software-updates/eacdoojigger/assets/screenshot-9.png)


