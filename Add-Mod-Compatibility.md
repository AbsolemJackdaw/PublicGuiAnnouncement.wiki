# Adding Mod Support

[Create a Resource Pack tutorial](https://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack)  

You can also check out the (not provided) Resource Pack for P.G.A  
The Structure is as followed > assets\publicguiannouncement\screenrender.json

A second solution is making a PR for [this ](https://github.com/ArtixAllMighty/PublicGuiAnnouncement/blob/master/src/main/resources/screenrender.json) file.  
I will periodically output new resourcepacks myself with added mod compatibility.  

## What's inside of the JSON ?   
  
``{  
 "screens" : [  
	"InventoryScreen#minecraft:textures/gui/container/inventory.png"  
 ]  
}``

the "screens" tag :   
this tag is searched by the mod to start loading in screens.  
  
What follows is an array of information :  
* every piece of information is seperated by a '#'  

First argument :  
* The class name of the container or screen that we will be tracking to open a PGA Screen of.  

Second Argument :  
* The path of the texture that we are supposed to display.  
  
This is the basics.  
This will load in a texture of size 255x255 with a texture size of 176x166.   
This is minecraft's most default size of inventory textures.  
  
If your texture is any other size , read more bellow the image.  

![](https://i.imgur.com/COIEmij.jpg)  
  
  
Third  Argument  
* The X size of the image that needs to be drawn (defaults to 176 if left out)  

Fourth Argument  
* The Y size of the image that needs to be drawn (defaults to 166 if left out)  

#### /!\ the previous two arguments can be left out to resort to default sizes.  
#### if however you wish to add the last two arguments , you _HAVE TO_ fill out the previous two arguments.  

Fifth Argument
* The X Size of the Texture (defaults to 255)  

Sixth Argument
* The Y size of the texture (defaults to 255)  

The last 4 arguments are handy when you have a texture that both hasn't got default texture size of file size.  
A sample of this is the Villager UI Screen :  

``	"MerchantContainer#minecraft:textures/gui/container/villager2.png#276#166#512#256",
``    

![](https://i.imgur.com/d8XtlgU.png)  