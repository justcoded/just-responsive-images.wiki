We have 3 new template functions:

### rwd_attachment_image

**`rwd_attachment_image( $attachment = null, $size = 'thumbnail', $tag = 'picture', $attr = array() )`**

|Type|Variable|Description|
|---|----|-------|
|`WP_Post\|int\|null`| **$attachment**|Atatchment object, Attachment ID or null. In case of null the function will search current post featured image.|
|`string\|array`| **$size**| Image size name or array of sizes. We will check this option in more details below.|
|`string`| **$tag**| Available options are 'picture' and 'img'. The html tag, which will be used for image generation. Default 'picture'.|
|`array`| **$attr**| Additional html attributes to be used for main tag (for example "class", "id", etc.).|

Basic usage example:
```php
rwd_attachment_image(
    $attchment,                    // Attachment object or ID.
    'large',                       // Needed image size.
    'picture',                     // Tag: picture or img.
    array(                         // Additional html attributes.
        'id'    => 'picture-id',
        'class' => 'some-class',
    )
);
```

**$size** option as array:

Sometimes mobile images are different from desktop images and there is a need to use another attachment image for smaller sizes. To support this feature you can pass array here and specify which size use another attachment ID or object. Let's check the example:
```php
rwd_attachment_image(
    $featured_image_id,
    array(
        'visual',  // main size, which should be rendered; it should has a zero key!
        'mobile' => $mobile_image_id, // rewrite a key under 'visual' main size to use another image 
    ),
    'picture',
    array(         
        'id'    => 'picture-id',
        'class' => 'some-class',
    )
);
```
If you need to get generated `HTML` code without printing it on the page, you can use the `get_rwd_attachment_image()` function with the same parameters.

**Important:** If you use retina multipliers we do not recommend to use 'img' tag with sized array. In this case browser will automatically decide which image will be renedered and you won't get the same images on specific resolution in all browsers/devices.

### rwd_attachment_background

**`rwd_attachment_background( $selector, $attachment = null, $size = 'thumbnail' )`**

|Type|Variable|Description|
|---|---|---|
|`string`|**$selector**|CSS selector to be used inside inline styles code.|
|`WP_Post\|int\|null`|**$attachment**|Atatchment object, Attachment ID or null. In case of null the function will search current post featured image.|
|`string\|array`|**$size**|Image size name or array of sizes. Same as for `rwd_attachment_image()`.|

This function generate css styles and place them inside "buffer". This buffer will be printed in `wp_footer()`.

If you want to print it earlier you can use next template function:

### rwd_print_styles

**`rwd_print_styles()`**

This function print styles from buffer, which were generated in `rwd_attachment_background()`.
