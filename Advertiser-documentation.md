# Creating ads
To create an ad, simply create an XML file on your server and give the link to server owners. For what to put in that file, follow this guide. 

***

# Referral links
Referral links are the easiest way to pay server owners. In order to specify a referral link, simply add the attribute `reflink` to the root tag and use a server side language such as PHP or Python to generate a unique link. The plugin sends a get request to the XML file with the parameter "paypal" (eg: `?paypal="email@example.com"`). Although players can get a clickable link by typing `/getlink` in game, It is recommended using a URL shortener with an API such as [Polr](http://polr.me/) or [Bitly](https://bitly.com/). Polr has a public API and can be used by adding the get paramater `action=shorten` and `url` to the URL `http://polr.me/publicapi.php`. Example: `http://polr.me/publicapi.php?action=shorten&url=http://www.google.com`. It will return the shortened link.

***

# Additional get parameters
Later versions of MCAds send some extra get parameters.
* `version`- version of MCAds.
* `language`- language code (ISO 639-1)

# Becoming featured
Becoming featured allows your ad to display on all servers that have the option enabled in the config. To become featured for one month, simply send an email to featured@mcads.net. Make sure to include location(eg: scoreboard), pay per click, and a bid amount.

***

# Ad types
MCAds currently can display ads in 4 locations. Ad XML files are different for each. All ads support colors. To add colors to your ad, simply put an [& code](http://ess.khhq.net/mc/) in front of it. To prevent XML from parsing the & code, for example, put `&amp;1` instead of `&1`. Ads also support 2 tags:
* {name} - replaced with player's name
* {displayname} - replaced with player's nickname or username if none is set
All ads follow a similar format. The opening and closing XML tags are the location/type of ad. In the body, <line> tags are used for each line of the ad and <image> tags are supported in certain ad types.

## Scoreboard
Scoreboard ads are displayed in game on the scoreboard/sidebar. These ads have a limit of 15 lines with 16 characters per line. Color codes count as characters eg:(`&amp;1` counts as 2 characters). In order to display in a specified order, the advertiser needs to specify a number attribute with each tag. The lines are sorted in descending order based on the numbers. 
Example:
```
<scoreboard reflink="http://www.google.com">
  <line number="3">&amp;cHey &amp;a{name}</line>
  <line number="1">Buy our stuff</line>
  <line number="2">Want free stuff</line>
</scoreboard>
```
Displays:

![Scoreboard example](https://examples.mcads.net/images/scoreboard.png)

## Chat
Chat ads are simply messages that are automatically sent to the player on an interval defined by the server owner. They are similar to scoreboard ads, but have no limits. Links are clickable and images are supported. Simply add the tag <image> at the beginning of the file and put the URL to the image. PNG and GIF are both supported.
Example:
```
<chat reflink="http://mcads.net">
  <image height="8">http://i.imgur.com/JBC9i1E.png</image>
  <line>Hello, &amp;a{displayname}</line>
  <line>Look at our &amp;6awesome &amp;rad!!!!!!!</line>
  <line>You should buy our stuff</line>
  <line>Because of the awesomeness of our &amp;dAd</line>
</chat>
```
Displays:
 
![Chat example](https://examples.mcads.net/images/chat.png)

## Bossbar
Bossbar ads are one line and display near the top of the game. They also support replacing {name} with the player's name, replacing {displayname} with their nickname, and colors/formatting. Bossbar ads are limited to 64 characters, but this includes colors codes eg:(`&amp;1` counts as 2 characters) and player names/displaynames. The server owner can specify text to display before the ad, which counts toward characters too. To be safe, it is best to limit the ad to about 50-55 characters.
Example:
```
<bossbar reflink="http://polr.me/e5">
  <line>Hello, {name}. Buy our stuff at &9http://polr.me/e5.</line>
</bossbar>
```
Displays:

![Bossbar example](https://examples.mcads.net/images/bossbar.png)

## Hologram
Holographic ads float in game in locations specified by the server staff. They support colors/formatting, {name} and {displayname}, images, and also [HoloAPI tags](https://github.com/DSH105/HoloAPI/wiki/Tags-and-Placeholders). Note: there is currently a bug with the item tag that causes it and all lines below it not to display.
Example:
```
<hologram>
  <line>Hello! &amp;a{name}</line>
  <line>&amp;2&amp;lBacon &amp;rtastes good</line>
  <line>Players online &amp;6%playercount%</line>
  <line>Look at this &amp;4apple</line>
  <image height="8">http://img2.wikia.nocookie.net/__cb20120312004955/minecraft/images/7/7d/Apple.png</image>
</hologram>
```
Displays:

![Hologram example ad](https://examples.mcads.net/images/hologram.png)

*** 

##IRC
Feel free to join #mcads-dev on [EsperNet](http://webchat.esper.net/).