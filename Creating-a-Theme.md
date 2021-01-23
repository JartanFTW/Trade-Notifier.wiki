The Theme Setup file has a variety of settings that can be used to personalize a theme, this segment of the documentation will be dedicated to each setting and how they can be used and/or added to.  

To edit a json file you can simply open it with your favorite text editor.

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
> Item Image Size allows the user to specify what size they would like the trade's item asset pictures to be. These are the pictures of the ROBLOX items involved in the trade.  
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
> Give Items is where the positions for each given items' asset image is stored. Unlike the other coordinates in theme_setup.json which require the top left corner position, the position entered here is the center coordinate of the image.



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
>
> Take Item's format matches the same as give_items, however is for each receiving item's asset image. See give_items for more details.



### drawn_text
> type: dictionary  
>
> example:  
>
>     "drawn_text": {
>
>        "text_name": {
>            "text": "text content {give_rap} {take_rap}",
>            "font_file_name": "font_name.ttf",
>            "font_size": 15,
>            "top_left_position": [650, 85],
>            "rgb": [0, 128, 0]
>        },
>        
>        "text_name_2": {
>            "text": "text content {give_roli_value} {take_roli_value}",
>            "font_file_name": "font_name.ttf",
>            "font_size": 25,
>            "top_left_position": [600, 200],
>            "rgb": [0, 0, 128]
>        }
>     }
>
> Drawn Texts are very useful as they are extremely adaptable.
>  
> Not only can any font be chosen for as many text objects as desired, font size, color, and position can also be changed.
>
> In order for a Drawn Text to work, the font file must be provided in the theme's folder, and font_file_name must match the fonts name.
>
> To position the Drawn Text, input the top left position of the text under top_left_position.
>
> To change the color of Drawn Text, change the rgb to the rgb numbers desired.
>
> In order to create more text objects, another text_name will need to be chosen as can be seen with the example above with text_name_2 (very creative). There cannot be two duplicate names.
> 
> Note: Keywords require curly braces around them {} in order to be filled.
>
> On-top of that, texts have certain keywords that you can enter that will be filled in automatically. Currently those keywords are:
> * {give_rap} = The total rap the user is trading away.
> * {take_rap} = The total rap the user is receiving.
> * {give_roli_value} = The total rolimons value that the user is trading away.
> * {take_roli_value} = the total rolimons value the user is receiving.
> * {give_username} = The username of the bot user.
> * {take_username} = The username of the trade partner.
> * {give_user_id} = The _ROBLOX_ id of the bot user.
> * {take_user_id} = The _ROBLOX_ id of the trade partner.



### drawn_images
> type: dictionary  
>
> example:  
>
>     "drawn_images": {
>
>        "robux_symbol": {
>            "file_name": "robux.png",
>            "top_left_position": [250, 250],
>            "transparency": true
>        }
>
>     }
>
> Drawn Images is also extremely useful for theme customization.  
>
> The formatting for Drawn Images is very similar to that of Drawn Texts.
>
> In order for a Drawn Image to work, the image file must be provided in the theme's folder, and file_name must match the images name.
>
> To position the Drawn Image, input the top left position of the image under top_left_position.
>
> Transparency can either be true or false, and enables opacity on the provided image, if the image has it.
>
> In order to create more image objects, another image name will need to be chosen, similar to that of text_name from Drawn Images. From the example, in order to create another exact same image, robux_symbol would have to be changed to something else. There cannot be two duplicate names.
  
  
  
This concludes the documentation for theme_setup.json. This documentation will be updates over time as more features are added.