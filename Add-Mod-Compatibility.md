# Adding Mod Support

[Create a Resource Pack tutorial](https://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack)  

The structure is flexible :   
as long as your stuff is in __assets/any_modid_goes/load_screens/__ your json file should be loaded, regarding of name.

A second solution is making a PR for [this ](https://github.com/ArtixAllMighty/PublicGuiAnnouncement/blob/master/src/main/resources/assets/publicguiannouncement/screenrender.json) file.  
I will periodically merge those Pull Requests for a more global mod friendly use and less need for Resource Packs.  

## What's inside of the JSON ?   
  
``` 
{
	"screens" : [{
			"class" : "net.minecraft.client.gui.screen.inventory.InventoryScreen", 
			"texture" : "minecraft:textures/gui/container/inventory.png"
		}]
} 
```

the "screens" tag :   
this tag is searched by the mod to start loading in screens.  
  
#### What follows is an array of information :  

There are two main elements :  
* "class" : should be the _full class path_ of the screen we want to track.  
* "texture" : should be the formatted Resource Location path.   
__any existing (vanilla, modded or resource pack) path will do.__ 
  
These are the basics.  
With just these (mandatory) arguments, the mod will load in a texture file of size 255x255 with a texture size of 175x165.   
This is minecraft's most default size of inventory textures.  
  
If your texture is any other size , read more bellow the image.  

![](https://i.imgur.com/COIEmij.jpg)  
  
  
There are Three Secondary arguments :  
* "size" : defines the size of the texture to draw. if you leave these out, it will resort to the default 175 x 165
* "texSize" : defines the size of the file. if you leave these out, it will resort to the default 255 x 255
* "fullSize" : this argument takes priority over both others and cannot be used in conjuction to. This argument, that takes one full number, defines a square file of size X with the same texture size

___/!\ "size" and "texSize" can be used individually undependant of one another. "fullSize" should be used when _NOT_ using the two others. They aren't mixable. "fullSize" takes priority over the two others and the mod will ignore "size" and "texSize"___


A sample of this is the Villager UI Screen :  

``` 
{
	"screens" : [{
			"class" : "net.minecraft.client.gui.screen.inventory.InventoryScreen", 
			"texture" : "minecraft:textures/gui/container/inventory.png"
		     },{
			"class" : "net.minecraft.client.gui.screens.inventory.MerchantScreen", 
			"texture" : "minecraft:textures/gui/container/villager2.png", 
			"size" : [276, 166], 

			"texSize" : [512, 256]
		    }]
}		
 ```   

![](https://i.imgur.com/d8XtlgU.png)   

# Note To Developers !
If you want to add native mod support, you can easily do so.  
The json files can be located in assets/yourmodid/load_screens/  
The logic behind the loading of the json files can be found here :  
[LINK HERE](https://github.com/AbsolemJackdaw/PublicGuiAnnouncement/blob/1.19.2/Common/src/main/java/subaraki/pga/util/ScreenPackReader.java)  
As shown, the resources are loaded by the minecraft resource manager , so after all mods are detected and resources are added to the game.
