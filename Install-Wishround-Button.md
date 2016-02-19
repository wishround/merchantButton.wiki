![Wish It! Button Image](https://az798174.vo.msecnd.net/mainprodcdn/13f65bc8f5644067aefa7a8450bf2f8977e4c09191ba422b92f8e527c5e343a6.png)

# Contents
[Use Case Workflow](#use-case-workflow)  
[Button Code](#button-code)  
[Development & Production](#development--production)  
[Whitelist](#add-wishround-servers-to-white-list)  
[Examples](#youtube-example-of-how-it-works)  


### Use Case Workflow

1. The customer on the Merchant's website chooses the goods or services, click "Wish It!" button.
![An example of Wishround button placement](https://az798174.vo.msecnd.net/mainprodcdn/92cb460a7afd4923882bcc55588ea42f0dbe8220bed54da180ace27c2e533f51.png)  
1. Wishround gets request from Button's code and check rights and Merchant domain  
1. Wishround parser starts to parse URL form request (product page URL)  
1. Wishround creates nice looking popup windows over Merchant site with Wish creation process.
![Start Wish Creating Process](https://az798174.vo.msecnd.net/mainprodcdn/7b33a01c86fd4909a48ec19807447c947059517b08e84d9eb4594fd4a30d3a33.png)
1. After creating the Wish (or in any time) User can return to website to continue shoping or go to Wish langing page on Wishround site.
1. The next steps of crowdfunding process don't apply to Merchant website and goes on Wishround side.

### Button code:
***
1. In `<head>` section of item page add

`<script type="text/javascript" src="https://az798174.vo.msecnd.net/mainprodcdn/pl_mwishitif.min.js"></script>`

2. On item page add button in your style (with Wishround logo) 

`<a href="#" onclick="wishroundCreateWishitIframe({mid: 'merchant_id', lang: 'pl'}); return false;">Na prezent!</a>`

Parameter `merchant_id` will be provided individually.
For localization, you can switch Wishround languages by using `lang` parameter (`'pl','en','ua'`)
Default parameter for Poland is `'pl'` Please provide text 'Wish It!' for English version, if exist.
***
If you want to install "Na prezent!" button not only on product page, you can use additional parameter "pu" to provide product URL for Wishround parser directly.
For example, you want to add "Na prezent!" in items gallery, on small preview of the products.
If you will not provide "pu" parameter Wishround engine will not understand which product user wants.
So code need to modify like that:

`<a href="#" onclick="wishroundCreateWishitIframe({mid: 'merchant_id', pu:'http://yourstore/productpage', lang: 'pl'}); return false;">Na prezent!</a>`

***

### Development & Production
Please provide Dev & Prod environment URL's for adding them to Wishround system

Integrations team: 
support@wishround.com

### Add Wishround servers to white list
Please add our servers to white list of your anti-spam or anti-ddos filters.
Our subnet masks is: `104.47.xx.xx`


### Youtube example of How it works
[Video on Youtube.com](https://www.youtube.com/watch?v=-GNhQx_DMfk)
[![How It Works (for Users)](https://az798174.vo.msecnd.net/mainprodcdn/b5841857551245c69b0e0a446da49b40259e0388236049d88671f3ecca9884c8.png)](https://www.youtube.com/watch?v=-GNhQx_DMfk&list=PLr3uYOWdrwTXwmmsjO2TajpW6N8gV9B2F&index=3 "How It Works (for Users)")

### Example of button installation
[Standard](https://www.dropbox.com/s/jiekfimwd1rgyn3/wish_it_button_standart.png?dl=0) |
[On hover](https://www.dropbox.com/s/y4lyhd26om1m01j/wish_it_button_on_hover.png?dl=0)

### ico, png, other Wishround graphics
[Download from Dropbox](https://www.dropbox.com/sh/9gos4ncml2l0tgc/AABeRFkCZzxSmgp2rbUQdDRca?dl=0)


### Main Process
1. Wishround parses all needed information from item page and creates a Wish.
2. All you need to do - just install a button with code on your items pages

### Highly recommended!
Do not show "Wish It!" button on out-of-stock items (you need to configure your site)