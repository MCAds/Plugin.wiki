# Types
String- a linear sequence of characters, words, or other data

Boolean- true or false

Integer- any whole number

Double- any number

Long- any number, but supports bigger values than double


# Options(not under anything and are general options for the plugin)
| Option | Explanation | Type |
| ---|---|---|
| paypal | Email you want payments sent to | Type
| language | Language (ISO 639-1) that your server uses | String
| featured | If featured ads should be displayed | Boolean
| cache-expiry | Time in minutes before clearing cache and updating ad files(this does not update ads, just the files) | Long
| images | If images should be allowed in ads | Boolean

# Ad options(options for the individual ads)
| Ad option | Explanation  |Type|
| ---|---| ---|
| enabled | If ad type is enabled | Boolean |
| delay | Time before switching to a new ad (in seconds)| Integer |