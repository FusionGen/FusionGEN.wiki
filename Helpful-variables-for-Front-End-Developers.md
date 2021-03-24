# Front-End Variables
FusionGen utilizes variables available to front-end developers

##### $isOnline 
- Determine is user is "online"
- Uses: `{if !$isOnline}{/if}`
    - Used to enable setting only if user is not logged in, and thus remove if user is logged in.

##### $url
- returns base_url() (application/config.php)
- uses: `{$url}`

##### $menu
- Loads items into sidebar menu
- Uses: `{foreach from=$menu_side item=menu_2}<li><a {$menu_2.link}>{$menu_2.name}</a></li>{/foreach} `

##### $sideboxes
- Loads modules into sidebar menu
- `{foreach from=$sideboxes item=sidebox}{/foreach} & {$sidebox.data}`

##### $slider
- Load Image Slider
- `{foreach from=$slider item=image}<a href="{$image.link}"><img src="{$image.image}" title="{$image.text}"/></a>{/foreach} `

##### MISCS
- {CHARACTER} This pulls the CharacterID or CharacterNAME from the Characters Database (Example: OMGhixD)
- {ACCOUNT} This pulls the AccountID or AccountNAME from the Account Database (Example: OMGhixD)