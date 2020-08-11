## `altis.consent.allowlisted_categories`

An array of always allowed consent categories.

### Parameters

**`$allowlisted_categories`** _(array)_ An array of default categories to consent to automatically.

### Source

File: [`inc/namespace.php`](https://github.com/humanmade/altis-consent/blob/master/inc/namespace.php)

## `altis.consent.consent_settings_fields`

Settings fields that appear on the Altis Privacy page.

### Parameters

**`$fields`** _(array)_ An array of settings fields with unique IDs, titles and callback functions in the following format:

```
$fields = [
	[
		'id'       => 'unique_setting_id',
		'title'    => __( 'Rendered Setting Label', 'altis-consent' ),
		'callback' => __NAMESPACE__ . '\\setting_callback_function',
	],
];
```

### Source

File: [`inc/settings.php`](https://github.com/humanmade/altis-consent/blob/master/inc/settings.php)

## `altis.consent.banner_options`

The available banner options to display on the options page.

### Parameters

**`$options`** _(array)_ An array of cookie banner options in the following format:

```
$options = [
	[
		'value' => 'none',
		'label' => __( 'Allow/Deny All Cookies', 'altis-consent' ),
	],
];
```

### Source

File: [`inc/settings.php`](https://github.com/humanmade/altis-consent/blob/master/inc/settings.php)