## Overview

The Altis Consent module comes with a default banner that can be customized via the [filters](../Altis-Consent-Filter-Reference) provided for the messaging and button text. However, those templates can be replaced entirely or only specific templates can be replaced by your own in a theme or plugin.

The default banner templates are located in the `/tmpl` directory. 

## Template files

### `consent-banner.php`

The main template file is [`tmpl/consent-banner.php`](https://github.com/humanmade/altis-consent/blob/master/tmpl/consent-banner.php). This file path can be customized with the [`altis.consent.consent_banner_path` filter](../Altis-Consent-Filter-Reference#altisconsentconsent_banner_path) and is loaded with the [load_consent_banner](../Altis-Consent-Public-Functions#load_consent_banner) function. 

This template loads the [`consent-updated`](#consent-updatedphp), [`cookie-preferences`](#cookie-preferencesphp) (if applicable), and [`button-row`](#button-rowphp) templates.

### `consent-updated.php`

This template displays the "preferences updated" messaging which can be filtered independently with the [`altis.consent.preferences_updated_message` filter](../Altis-Consent-Filter-Reference#altisconsentpreferences_updated_message). It is located at [`tmpl/consent-updated.php`](https://github.com/humanmade/altis-consent/blob/master/tmpl/consent-updated.php) but the template can be overridden with the [`altis.consent.consent_updated_template_path` filter](../Altis-Consent-Filter-Reference#altisconsentconsent_updated_template_path).

### `cookie-preferences.php`

This template pulls in the cookie consent categories from `WP_CONSENT_API::$config`, loops through them, and displays options for users to customize the types of cookie tracking they would like to allow. It uses the [`altis.consent.apply_cookie_preferences_button_text` filter](../Altis-Consent-Filter-Reference#altisconsentapply_cookie_preferences_button_text) for the "apply changes" button. 

The built-in CSS is designed to display the cookie preferences panel when the cookie preferences button is clicked. When the panel is displayed, the "allow only functional cookies" and "allow all cookies" buttons are hidden in favor of the more granular controls the preferences panel offers.

The template is located at [`tmpl/cookie-preferences.php`](https://github.com/humanmade/altis-consent/blob/master/tmpl/cookie-preferences.php) but the template can be overridden with the [`altis.consent.cookie_preferences_template_path` filter](../Altis-Consent-Filter-Reference#altisconsentcookie_preferences_template_path).

