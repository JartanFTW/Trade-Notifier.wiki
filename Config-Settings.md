The Horizon config is intentionally minimalistic, making it as easy as possible to setup for new or inexperienced users.  
  
### webhook
> A discord webhook is essentially a URL that Horizon sends data to, which Discord receives and then displays for you in the channel you created it in.
>
> For more information on how to create a Discord webhook and obtain a webhook url, please visit the [Discord Support Intro to Webhooks page](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks).  

### cookie
> A roblox .ROBLOSECURITY cookie must be entered here.

### rolimons_update_interval
> How often Horizon will update it's values from _Rolimons _in seconds. The default 3600 is usually acceptable.  
>  
> Setting this too low will likely result in _Rolimons_ blocking your IP, which will make Horizon inoperable.

### completed_trade_update_interval
> How often Horizon will check for new completed trades from roblox. The default 5 is usually acceptable.  
>  
> Setting this lower than 5 seconds will likely result in Roblox rate-limiting your IP address, which will cause issues and slow down Horizon.

### theme_name
> The name of the theme that Horizon should use. This should be the name of the folder in which theme_setup.json is located in.
>
> The default of basic_theme is acceptable.

### logging_level
> This determines how much detail about what Horizon is doing should be saved to log files.
>
> Unless Horizon is encountering issues, the default of 30 is usually acceptable.