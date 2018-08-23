# SocialEx (social_ex)
The SocialEx module allows to setup and display share current page to different social media platforms or web sites. It is rendered as block, you can place it anywhere of your Drupal web site.

Module provides links configuration with easy to use variable and generated tidy markup so this can be easily customized using CSS or template override.

Module provides all flexibility to add and configure share link, change display orders and so on. You can also completely disabled any services from configuration page.

## Other features
* Easily customized
* Available as a block
* Tidy markup
* Pre-configured popular social share link
* Generate WAI-ARIA attribute and valid markup
* Three pre-configured styles
* Easily customized with css style

## Available style for social share links disply
Default 
Plain white buttons available by default

![social_ex-default](https://user-images.githubusercontent.com/39402077/44447704-e2bb8e80-a5e0-11e8-9ddd-e5f032d8b895.png)


Black ( Css class: social_ex-black)

![social_ex-black](https://user-images.githubusercontent.com/39402077/44447714-ea7b3300-a5e0-11e8-82cd-d9c21d636900.png)


Round ( Css class: social_ex-round)

![social_ex-round](https://user-images.githubusercontent.com/39402077/44447720-f109aa80-a5e0-11e8-81ce-18f2c6623573.png)


## Usage guideline
### Configure SocialEx Block from Drupal Admin configuration
Home -> Administration -> Structure 
Place the SocialEx block to region you require to display social share links, optionally apply configuration to Block as necessary. 

![social_ex-block](https://user-images.githubusercontent.com/39402077/44448660-c4a35d80-a5e3-11e8-8917-6354284a88c2.png)

### SocialEx link(s) configuration
Navigate to Admin -> Configuration -> SocialEx settings

Settings has below configuration options:
- Add or modify social share links
- Add new social share linik
- Specify common configuration settings.

Each social share link available with configuration settings for:
- Link text: Link text information used to display as url text for link generated
- API Url: Specify the social sharing API ulr and optionally set parameters such as current page url, page titl etc. use the available token to set the vale for current page where link is presented. 
- Description: Description for the link, use as title attribute for link and alt attribute for image (if set), to generate link complying with accessibility guide line and web markup standards.
- Image link: Specify the image to use for icon image display for link, specify relative uri of website where icon image is available. By default SocialEx presented with Fontawesome icons.
- CSS class: Style class to customize the presentation for link, specific any custom class name available in website style.
- Target: Specifies where to open the link. 
- Display order: Order of the social link to render, after save configuration links are auto arrange in same order as it will be displayed in website block. 
- Disable: Disabled the settings for a specific link form appearing on website, while keeping configuration available. 

Additional customization configuration available form 'Presentation settings' 
- CSS class : Specify CSS class attribute to use for list. You can also specify custom css class from theme style. Use social_ex-black, social_ex-round to to enable the existing style as shown in above reference.
- Load fontawesome css: Optionally enable loading of Fontawesome css from CDN. Recommended if you are not loading fontawesome library form your local theme and using SocialEx style.  

![social_ex-settings](https://user-images.githubusercontent.com/39402077/44449496-38df0080-a5e6-11e8-841a-82be326c16fa.png)


