The theme_setup.json file has a variety of settings that can be used to personalize a theme, this segment of the documentation will be dedicated to each setting and how they can be used and/or added to.

Unless specified otherwise, setting names cannot be changed.

All coordinates match an [x, y] format, with [0, 0] being the top left pixel in an image.

### item_image_size
> **type**: string  
>
> **example**:  
>
> `"item_image_size": "110x110"`  
>
> **warning**: This option is required, and without a valid entry from the list below Horizon will not function.  
>
> item_image_size allows the user to specify what size they would like the trade's item asset pictures to be. These are the pictures of the ROBLOX items involved in the trade.  
>
> _ROBLOX_ offers a variety of sizes, however any size outside of this list is not offered by _ROBLOX_ for download:  
>
> > * 30x30
> > * 42x42
> > * 50x50
> > * 60x62
> > * 75x75
> > * 110x110
> > * 140x140
> > * 150x150
> > * 160x100
> > * 160x600
> > * 250x250
> > * 256x144
> > * 300x250
> > * 304x166
> > * 384x216
> > * 396x216
> > * 420x420
> > * 480x270
> > * 512x512
> > * 576x324
> > * 700x700
> > * 728x90
> > * 768x432



### give_items
> type: dictionary  
>
> example: 
>
>     "give_items": {
>        "item_1_center_position": [135, 145],  
>        "item_2_center_position": [285, 145],  
>        "item_3_center_position": [435, 145],  
>        "item_4_center_position": [585, 145]  
>     }
>
> warning: This option is required, along with the options within it, and without it Horizon will not function.  
>
> give_items is where the positions for each given items' asset image is stored. Unlike the other coordinates in theme_setup.json which require the top left corner position, the position entered here is the center coordinate of the image.



### take_items
> type: dictionary  
>
> example:  
>
>     "take_items": {
>        "item_1_center_position": [135, 405],  
>        "item_2_center_position": [285, 405],  
>        "item_3_center_position": [435, 405],  
>        "item_4_center_position": [585, 405]  
>     }
>
> warning: This option is required, along with the options within it, and without it Horizon will not function.
> take_items format matches the same as give_items, however is for each receiving item's asset image. See give_items for more details.



### drawn_text
> type: dictionary
> example: 