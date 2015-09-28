### Button code:

***
1. In `<head>` section of item page add
`<script type="text/javascript" src="source_site"></script>`

2. On item page add button (with Wishround style) 
`<a href="#" onclick="wishroundCreateWishitIframe({mid: 'merchant_id', lang: 'pl'}); return false;">Wish It!</a>`

Parameters `source_site` and `merchant_id` will be provided individually.
For localization, you can switch Wishround languages by using `lang` parameter (`'pl','en','ua'`)
Default parameter for Poland is `'pl'`
***

### Development & Production
Please provide Dev & Prod environment URL's for adding them to Wishround system

Integrations team: 
dev@wishround.com

### Youtube example of How it works
[Video on Youtube.com](https://www.youtube.com/watch?v=-GNhQx_DMfk)


### Example of button installation
[Стандартное положение](https://www.dropbox.com/s/jiekfimwd1rgyn3/wish_it_button_standart.png?dl=0)
[При наведении курсора (hover)](https://www.dropbox.com/s/y4lyhd26om1m01j/wish_it_button_on_hover.png?dl=0)

### ico, png, other Wishround graphics
[Download from Dropbox](https://www.dropbox.com/sh/9gos4ncml2l0tgc/AABeRFkCZzxSmgp2rbUQdDRca?dl=0)


### Main Process
1. Wishround parses all needed information from item page and creates Wish.
2. All you need to make it possibel - just install button with code on your items pages

### Highly recommended
Do not show "Wish It!" button on out of stock items (you need to configure your site)