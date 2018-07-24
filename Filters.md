## Available filters

WooCommerce checkout filters, these all let you edit different parts of the checkout process.

![mailchimp](https://user-images.githubusercontent.com/1636310/43140342-afc1f09c-8f4b-11e8-9595-b9520b6e0e9c.png)

`ul_mc_checkout_title` - The title in WooCommerce signup box.

`ul_mc_checkout_checkbox_label` - The checkbox label in WooCommerce signup box.

`ul_mc_checkout_paragraph_one` - This is for the paragraph **before** the opt-in checkbox

`ul_mc_checkout_paragraph_two` - This is for the paragraph **after** the opt-in checkbox


## Merge fields

You can tweak the merge fields using this filter.

`ul_mc_custom_merge_fields` - An array of merge fields sent to MailChimp.

## Example use of filters

Setting up merge fields that will be sent to MailChimp

```
function my_custom_merge_fields( $merge_fields ) {

    // You use the field name
    // $merge_fields['CUSTOM'] = 'Custom data processing here';

    // Or use the field key
    $merge_fields['MERGE5'] = 'Custom data processing here';

    return $merge_fields;

}
add_filter( 'ul_mc_custom_merge_fields', 'my_custom_merge_fields' );

```

Tweaking any of the text based filters above.

```
function my_custom_title( $example ) {
    return 'My custom title';
}
add_filter( 'ul_mc_checkout_title', 'my_custom_title' );
```
