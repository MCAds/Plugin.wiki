# Creating ads
To create an ad, simply create an XML file on your server. 

***

# Referral links
Referral links are the easiest way to pay server owners. In order to specify a referral link, simply add the attribute reflink to the root tag. It is recommended to use a server language as servers will send a get request to the XML file with the parameter "paypal" (eg: `http://example.com/ad.php?paypal="email@theirdomain.com"`)

***

# Ad types
MCAds currently can display ads in 4 locations. Ad XML files are different for each. All ads support colors. To add colors to your ad, simply put an [& code](http://ess.khhq.net/mc/) in front of it. To prevent XML from parsing the & code, instead of `&<code>`, put `&amp;<code>`.

## Scoreboard
Scoreboard ads are displayed in game on the scoreboard/sidebar. These ads have a limit of 15 lines with 16 characters per line. In order to display in a specified order, the advertiser needs to specify a number attribute with each tag. The lines are sorted in descending order based on the numbers. 
Example:
`<scoreboard reflink="http://www.google.com">
<line number="3">&amp;cHello!</line>
<line number="1">Buy our stuff</line>
<line number="2">Want free stuff</line>
</scoreboard>`
This will display as

![Scoreboard example](http://mcads.net/examples/scoreboard.png)

## Chat
Chat ads are simply messages that are automatically sent to the player on an interval defined by the server owner. They are similar to scoreboard ads, but have no limits. Putting {name} in an ad will be replaced with the player's username. {displayname} will be replaced with their nickname or username if none is set. Links are also clickable.
Example:
`<chat reflink="http://mcads.net">
<line>Hello, &amp;a{displayname}</line>
<line>Look at our awesome ad!!!!!!!</line>
<line>You should buy our stuff</line>
<line>Because of the awesomeness of our &amp;dAd</line>
</chat>`
This will display as: 

![Chat example](http://mcads.net/examples/chat.png)
