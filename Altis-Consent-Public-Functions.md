**Note:** All the functions in the Altis Consent plugin use the `Altis\Consent` namespace except where noted.

## `load_consent_banner`

Loads the templates used to display the cookie consent banner. The path to the banner can be customized using the [`altis.consent.consent_banner_path`](https://github.com/humanmade/altis-consent/wiki/Altis-Consent-Filter-Reference#altisconsentconsent_banner_path) filter.

* Uses [`load_template`](https://developer.wordpress.org/reference/functions/load_template/)
* Uses [`cookie_consent_saved`](#consent_cookie_saved)
* Uses [`should_display_banner`](#should_display_banner)

### Example
```php
function render_consent_banner() : string {
    ob_start();
    load_consent_banner();
    return ob_get_clean();
}
```

## `consent_cookie_saved`

Checks if the client machine has any stored `wp_consent_*` cookies.

* Uses [`WP_CONSENT_API`]()

### Example
```php
if ( ! Altis\Consent\cookie_consent_saved() ) {
    // do something if there are no valid consent cookies
}
```

### Return
_(bool)_ Returns true if consent has been given previously and the consent cookie is not expired.

## `get_consented_categories`

Gets an array of cookie consent categories that have consent. An list of categories that are considered to be _always allowed_ can be filtered using the [`altis.consent.allowlisted_categories`](https://github.com/humanmade/altis-consent/wiki/Altis-Consent-Filter-Reference#altisconsentallowlisted_categories) filter. The default categories that are always allowed are `functional` and `statistics-anonymous`.

* Uses [`WP_CONSENT_API`]()
* Uses [`wp_has_consent`](https://github.com/humanmade/altis-consent/wiki/WP-Consent-API-Function-Reference#wp_has_consent)

### Example
```php
if ( in_array( $category, Altis\Consent\get_consented_categories(), true ) ) {
    // do something if the category has been consented to
} else {
    // do something else
}
```

### Return
_(array)_ Returns an array of all the cookie categories for which consent has been given.

## `register_cookie`

Wraps around `wp_add_cookie_info` to pass in intelligent defaults as well as ensuring that the consent cookie expiration matches the expiration set in the Altis Privacy options page.

### Parameters

**`$args`** _(array)_ An array of arguments to pass to `wp_add_cookie_info`. Accepted arguments are:

- `name` _(string)_ (Required) The name of the cookie.
- `plugin_or_service` _(string)_ (Required) Plugin or service that sets cookie (e.g. Google Maps).
- `category` _(string)_  (Required) One of `'functional'`, `'preferences'`, `'statistics-anonymous'`, `'statistics'`, or `'marketing'`.
- `function` _(string)_ What the cookie is meant to do (e.g. 'Store a unique User ID').
- `collected_personal_data` _(string)_ Type of personal data that is collected.
- `member_cookie` _(bool)_ Whether the cookie is relevant for members of the site only.
- `administrator_cookie` _(bool)_ Whether the cookie is relevant for administrators only.
- `type` _(string)_ One of `'HTTP'`, `'LOCALSTORAGE'`, or `'API'`.
- `domain` _(string|bool)_ (Optional) Domain on which the cookie is set. Defaults to the current site URL.

* Uses [`Settings\get_consent_option`](#settingsget_consent_option)
* Uses [`wp_parse_args`](https://developer.wordpress.org/reference/functions/wp_parse_args/)
* Uses [`WP_Error`](https://developer.wordpress.org/reference/classes/wp_error/)
* Uses [`wp_add_cookie_info`](https://github.com/humanmade/altis-consent/wiki/WP-Consent-API-Function-Reference#wp_add_cookie_info)

### Example

```php
function register_cookies() {
    Altis\Consent\register_cookie( 'AMP_token', 'AMP', 'marketing', __( 'Session' ), __( 'Store a unique user id.') );
}
add_action( 'plugins_loaded', 'register_cookies' );
```

## `should_display_banner`

Determines whether the banner should be displayed. Uses the `display_banner` setting defined in the admin but can be filtered by using the [`altis.consent.should_display_banner`](https://github.com/humanmade/altis-consent/wiki/Altis-Consent-Filter-Reference#altisconsentshould_display_banner) filter.

* Uses [`Settings\get_consent_option`](#settingsget_consent_option)

### Return

_(bool)_ Whether the banner should be displayed.

### Example
```php
function load_consent_banner() {
    // Check if we need to load the banner.
    if ( ! consent_cookie_saved() && should_display_banner() ) {
            load_template( plugin_dir_path( __DIR__ ) . 'tmpl/consent-banner.php' );
    }
}
```

## `get_cookie_policy_url`

Retrieves the URL to the cookie policy page. Can be filtered by the [`altis.consent.cookie_policy_url`](https://github.com/humanmade/altis-consent/wiki/Altis-Consent-Filter-Reference#altisconsentcookie_policy_url) filter.

* Uses [`Settings\get_consent_option`](#settingsget_consent_option)
* Uses [`get_post_type`](http://developer.wordpress.org/reference/functions/get_post_type/)
* Uses [`get_page_uri`](http://developer.wordpress.org/reference/functions/get_page_uri/)

### Return

_(string)_ The cookie policy page URL.

### Example
```php
<div class="cookie-consent-policy">
    <a href="<?php echo esc_url( Altis\Consent\get_cookie_policy_url() ); ?>">
        <?php esc_html__( 'Read our cookie policy', 'altis-consent' ) ); ?>
    </a>
</div>
```

## `Settings\get_consent_option`

**Note:** Defined in the `Altis\Consent\Settings` namespace.

Get a specific consent option, if one exists. If no parameters are passed, returns all the saved consent option values.

* Uses [`get_option`](https://developer.wordpress.org/reference/functions/get_option/)

### Parameters

**`$option`** _(mixed)_ (Optional) A consent option name. The option must exist in the `cookie_consent_options` group. Default is an empty string. If no value is passed, all the saved `cookie_consent_options` option values will be returned.

**`$default`** _(mixed)_ (Optional) A default value to return if no option for that value has been set. Default is an empty string. Requires an `$option` parameter to be passed.

### Return

_(mixed)_ The value for the requested option, or an array of all `cookie_consent_options` if nothing was passed.

### Example
```php
$cookie_expiration = Altis\Consent\Settings\get_consent_option( 'cookie_expiration', 30 );
```

## `Settings\get_default_banner_message`

**Note:** Defined in the `Altis\Consent\Settings` namespace.

Gets the default banner message. Filterable with the [`altis.consent.default_banner_message`](https://github.com/humanmade/altis-consent/wiki/Altis-Consent-Filter-Reference#altisconsentdefault_banner_message) filter.

### Return

_(string)_ The default cookie consent banner message.

### Example
```php
use Altis\Consent\Settings;

if ( ! Settings\get_consent_option( 'banner_message' ) ) {
    echo wp_kses_post( Settings\get_default_banner_message() );
}
```

## `Settings\render_secondary_button`

**Note:** Defined in the Altis\Consent\Settings namespace.

Display a secondary button.

Used to create the Create Policy Page buttons, but can be filtered and used for other things.

### Parameters

**`$button_text`** _(string)_ The text to display in the button.

**`$value`** _(string)_ The button value. On the settings page, this is used to determine the type of policy page the buttons create.

**`$type`** _(string)_ The html button type. The default value is `'submit'`, and valid values are `'submit'`, `'reset'`, and `'button'`. Invalid values revert to `'submit'`.

### Example
```php
Settings\render_secondary_button( __( 'Create Cookie Policy Page', 'altis-consent' ), 'cookie_policy' );
```