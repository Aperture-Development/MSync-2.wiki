# Workshop ( recommended )

For this way you need to add a workshop collection to your server and add MSync 2 to it. This way your server will automatically update to the newest MSync 2 version when it gets released and you restart your server.

1. First create a workshop collection and add all Workshop addons to it that you need. You can also add ULib and ULX to it. Then add MSync 2 ( https://steamcommunity.com/sharedfiles/filedetails/?id=1636008512 ) to the collection.

2. Setup a steamAPI key, you need that for the server to be able to download Workshop addons. To do that navigate [here](https://steamcommunity.com/dev/apikey) and log in with your steam account. Then enter a domain name and click "Register". You should not be presented with a key. Note the key down as we need it later.

3. Add the parameters ``+host_workshop_collection <collection id> -authkey <steam api key>`` to your servers startup options. Replace ``<collection id>`` with your collection id, you can find it by copying the link to your collection, the number at the end of the link is your workshop collection id ( https://steamcommunity.com/sharedfiles/filedetails/?id=1193880553 => CollectionID: 1193880553 ). When you added your collection ID, just replace ``<steam api key>`` with your steam api key. The Result should look simelar to this: ```+host_workshop_collection 1193880553  -authkey E8000000000001```

# GitClone

# Manual