The Theme Setup file has a variety of settings that can be used to personalize a theme, this segment of the documentation will be dedicated to each setting and how they can be used and/or added to.  

To edit a json file you can simply open it with your favorite text editor.

All coordinates match an [x, y] format, with [0, 0] being the top left pixel in an image or text. If center_on_position is enabled, the coordinate will be the center position (rounded).

The **only required** section to be in theme_setup.json is background_image. You can have a theme_setup that only contains {"background_image": "background.png"} and horizon will function. Don't want a section? Delete it. Don't want a sub-section? Delete it. Settings in sub-sections cannot be deleted though, it's all or nothing for settings.

Unless specified otherwise, section names cannot be changed.

### background_image
> **type**: string  
>  
> **example**:  
>  
> `"background_image": "background.png"`  
>  
> **warning**: This option is required, and without a valid entry Horizon will not function.  
>  
> **background_image** = The name and extension of the background image you want. The image must be in the same folder as theme_setup.json  

## give & take
> **type**: dictionary  
>  
> These sections have 4 different items in each of them, but this documentation will only list one. Each item should be named "itemX" where x is a number from 1-4 and doesn't repeat.  
>  
> **example**:  
>  
>     "give": {  
>        "item1": {  
>           "size": [110, 110],  
>           "position": [250, 250],  
>           "center_on_position": true,  
>           "transparency": true  
>        }  
>     }  
>  
>  
> **size** - The size of the item image. Can be anything desired with a minimum of [1, 1], Horizon will automatically resize it.  
> **position** - The position of the image. By default this is the top left corner of the image, however, if center_on_position is enabled, it will be the center position (rounded) of the image.  
> **center_on_position** - If set to true, the position will be the center (rounded) of the image.
> **transparency** - If set to false, all transparency will be replaced with white.

### drawn_text
> **type**: dictionary  
>
> **example**:  
>
>     "drawn_text": {
>
>        "text_name": {
>            "text": "text content {give_rap} {take_rap}",
>            "font_file": "font_name.ttf",
>            "font_size": 15,
>            "position": [650, 85],
>            "center_on_position": false,
>            "rgba": [0, 128, 0, 255],
>            "stroke_rgba": [0, 0, 0, 255],
>            "stroke_width": 1
>        },
>        
>        "text_name_2": {
>            "text": "text content {give_roli_value} {take_roli_value}",
>            "font_file": "font_name.ttf",
>            "font_size": 25,
>            "position": [600, 200],
>            "center_on_position": false,
>            "rgba": [0, 0, 128, 255],
>            "stroke_rgba": [0, 0, 0, 255],
>            "stroke_width": 1
>        }
>     }
>
> **text_name** - Anything you want to represent that section of the setup. This doesn't really matter- but you cannot have two named the same thing.  
> **text** - The text that you want to be written. Keywords can be used here. See below for more details on keywords.  
> **font_file** - The name and extension of the font you want to use. The font file must be in the same folder as theme_setup.json  
> **font_size** - The size of the text/font you want.
> **position** - The position of the text. By default this is the top left corner of the image, however, if center_on_position is enabled, it will be the center position (rounded) of the image.  
> **center_on_position** - If set to true, the position will be the center (rounded) of the text.
> **rgba** - The red/green/blue/alpha code desired for the text. Alpha is how 'see-through' it is, with 0 being invisible and 255 being completely visible.
> **stroke_rgba** - The red/green/blue/alpha code desired for the text stroke. The stroke is essentially the 'outline' of the text.
> **stroke_width** - How many pixels wide the stroke will be.
>
> Note: Keywords require curly braces around them {} in order to be filled.
>
> On-top of all the above listed customization options, texts have magical keywords that you can input in the 'text' section that will be filled in automatically at runtime. Currently those keywords include:
> * {**give_rap**} = The total rap the user is trading away.
> * {**take_rap**} = The total rap the user is receiving.
> * {**give_roli_value**} = The total rolimons value that the user is trading away. If the user has add_unvalued_to_value enabled in their config, the RAP of any unvalued items will be added to this.
> * {**take_roli_value**} = the total rolimons value the user is receiving. If the user has add_unvalued_to_value enabled in their config, the RAP of any unvalued items will be added to this.
> * {**give_robux**} = The amount of robux the bot user is giving.  
> * {**take_robux**} = The number of robux the trade partner is giving.  
> * {**give_user_id**} = The _ROBLOX_ id of the bot user.
> * {**take_user_id**} = The _ROBLOX_ id of the trade partner.
> * {**give_user_name**} = The username of the bot user. This is (I believe) the original username of the user, not including any name changes.  
> * {**take_user_name**} = The username of the trade partner. This is (I believe) the original username of the user, not including any name changes.  
> * {**give_user_display_name**} = The display name of the bot user. This will likely be what most Theme makers will want instead of {_give_user_name_}.  
> * {**take_user_display_name**} = The display name of the trade partner. This will likely be what most Theme makers will want instead of {_take_user_name_}.  
> * {**trade_status**} = The status of the trade. It will either be Completed or Inbound (changed from Open).  
>  
> The keywords from this point onwards apply to item numbers 1-4, but are only listed once under itemX where X is the item number.  
>  
> * {**give_itemX_id**} = The ID of the individual asset. This is **not** the asset ID, this is the ID of that particular 'one', one being that asset.
> * {**give_itemX_serial_number**} = The serial number of the item. Will be nothing if it doesn't have one.
> * {**give_itemX_asset_id**} = The asset ID of the item. This is what you see in the url bar on the items catalog page.
> * {**give_itemX_name**} = The name of the item.
> * {**give_itemX_recent_average_price**} = The RAP of the item. Will be 0 if there is no item.
> * {**give_itemX_original_price**} = The original price of the item. This will be nothing if it didn't have an original price.
> * {**give_itemX_asset_stock**} = The original stock of the item. This will be nothing if the item didn't have an original stock.
> * {**give_itemX_roli_value**} = The Value of the item. Will be 0 if there is no item or if the item is unvalued. If config is set to value rap items at rap, will be rap.

### drawn_images
> **type**: dictionary  
>
> **example**:  
>
>     "drawn_images": {
>
>        "image_name": {
>            "file_name": "robux.png",
>            "size": [220, 250],
>            "position": [250, 250],
>            "center_on_position": true,
>            "transparency": true
>        }
>
>     }
>  
> **image_name** - Anything you want to represent that section of the setup. This doesn't really matter- but you cannot have two named the same thing.
> **file_name** - The name and extension of the image you want. The image must be in the same folder as theme_setup.json  
> **size** - The size of the item image. Can be anything desired with a minimum of [1, 1], Horizon will automatically resize it.  
> **position** - The position of the image. By default this is the top left corner of the image, however, if center_on_position is enabled, it will be the center position (rounded) of the image.  
> **center_on_position** - If set to true, the position will be the center (rounded) of the image.  
> **transparency** - If set to false, all transparency will be replaced with white.  
  
  
This page is updated to **Horizon v0.3.1-alpha**  
This concludes the documentation for theme_setup.json. This documentation will be updated over time as more features are added.  