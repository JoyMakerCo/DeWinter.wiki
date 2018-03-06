## WHAT ARE COLLECTIONS?

[[/images/collection.png]]

All completed art assets live in the Project, which is a reflection of the project files as on your hard drive (creatively, in the 'Art' folder). Since a large portion of the game is randomly generated, these files have to be randomly loaded multiple times.
Collections make this more efficient for several reasons:

* All instances of a type of asset (ie, Avatars, Background, Map Tiles, etc) point to a single collection, rather than having them scattered across the project
* Modifying assets in a collection affects that asset in every context it is used
* Adding an asset to a collection makes that asset immediately available everywhere that type of asset is used
* It's way more memory efficient

## HOW TO USE COLLECTIONS
Collections rely on art assets that are already in the project.

[[/images/carriage.png]]

Once they have been placed into the Art folder, find the collection that you want to add the asset to in the 'Collections' folder and select it.

[[/images/collections.png]]

The Inspector on the right-hand side of the screen will display the list of assets already in the collection. In order to add a new item to the end of the list, find the 'Size' field at the top of the list, and increase the value by 1.

[[/images/size.png]]

* At the bottom of the list is a duplicate of the second to last item. This is the new item, even though it looks like something that already exists.
* There will be an ID field that you can use to give your asset a unique identifier in the list. You can call it whatever you want, just make sure naming conventions are consistent. Ideally these IDs are all lowercase, all one word, and unique.
* Underneath the ID field will be a place to put your asset (it will be labeled 'Sprite' or 'Prefab' or something describing the type of asset). Find the asset in the art folder under "Project," and drag the asset into this field.

[[/images/addToCollection.png]]

## SPECIAL CASES
AvatarCollection and RoomColorConfig function a little differently, but the gist is the same.
* RoomColorConfig uses a color picker instead of an asset. The purpose it to allow you to change the highlight colors of map rooms without having to hunt for the room prefab. If you need more collections that use color pickers like this, let me know. It's really easy to make.
* AvatarCollection is essentially a collection of collections. This is necessary so that multiple states of an asset can be captured in this way. It also allows you to specify the Avatar's gender (preferably as something other than 'unspecified'). It also includes a field called 'Tags,' which is something I've been playing with as a way to delineate subsets of common assets within the collection. It works just like Tags in HTML, which make pages easier to find by giving them specific keywords to search on. I might add a 'Tags' field to the other collections as well.

## WHAT IF I NEED A COLLECTION THAT ISN'T HERE?
It's easy to make a new collection from the Assets->Create menu, but they need to be integrated into the code. The good news is, if you need to make a new collection, you can start adding assets to it immediately without having to wait for engineering.

