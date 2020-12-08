# Getting Started

### Requirements
* Grand Theft Auto IV
* ScriptHook
* ScriptHookDotNet
* [NativeUI](https://gtaforums.com/topic/965117-nativeui-for-grand-theft-auto-iv/)

### Important info: Shipping NativeUI with your mod
If you want to develop a menu for your mod, and you are ready to publish your mod, please note that NativeUI.dll always needs to be in the main directory of GTA IV! And not in your scripts folder.

## 1. Creating your first menu
Now it's time to create your first menu!

You can create a menu by using the **Menu** class.  
⚡ This class provides 1 event: OnSelectedIndexChanged

The constructor of the **Menu** class provides 2 basic paramenters: The title of the menu and the description of the menu. It also has 1 overload wich is the banner of the menu. You can change the banner of the menu by creating a new **Texture** with a image of the size **432 x 97**. Then you can pass your newly created Texture as the third parameter of the **Menu** coonstructor.

### C# example
`
var menu1 = new NativeUI.Menu("Title", "Description");
`
### VB.NET example
`
Dim menu1 as NativeUI.Menu = new NativeUI.Menu("Title", "Description")
`  

(I recommend you to put the codes shown above outside of your methods inorder to access your menu everywhere in your class)

## Changing settings for all menus
Inorder to navigate through your menu, you have to set your keys for the navigation.  
A import to the **System.Windows.Forms** Namespace is needed.
### C# example
NativeUI.Menu.Options.UpKey = Keys.NumPad8;  
NativeUI.Menu.Options.DownKey = Keys.NumPad2;  
NativeUI.Menu.Options.LeftKey = Keys.NumPad4;  
NativeUI.Menu.Options.RightKey = Keys.NumPad6;  
NativeUI.Menu.Options.AcceptKey = Keys.NumPad5;
### VB.NET example
The C# and the VB.NET code are the same, just remove the semicolons (;).  

The settings shown above are optimized to work with a NumPad.  
If you want to use your arrow keys instead, these are the names for each arrow key: UP, DOWN, LEFT, RIGHT

There are also 4 more options available:  
**NativeUI.Menu.Options.disablePhoneWhenMenuIsOpened** : This disables the phone.  
**NativeUI.Menu.Options.enableControllerSupport** : This allows the user to navigate through the menu with a controller.  
**NativeUI.Menu.Options.enableMenuSounds** : This enables sounds for the menu.  
**NativeUI.Menu.Options.disablePlayerMovementWhenMenuIsOpened** : This will disable the players movement and the phone if the menu is opened. Warning: If the player drives a vehicle and he opens the menu, this option will instantly stop the vehicle!  

## 2. Creating and adding new items to the menu
The current version (0.4) of NativeUI features 3 items: A normal item (also known as a button), a checkbox and a list item. 

⚡ Normal item events: OnClick  
⚡ Checkbox item events: OnCheckedChanged  
⚡ List item events: OnClick, OnSelectedIndexChanged, OnSelectedTextChanged  

Example to create and add a simple button item to the menu:
### C# example
`var uiMenuItem1 = new UI.UIMenuItem("Name", "Text", "Description", true/false);`  
`menu1.AddItem(uiMenuItem1);`  
### VB.NET example
`Dim uiMenuItem1 as UI.UIMenuItem = new UI.UIMenuItem("Name", "Text", "Description", true/false)`  
`menu1.AddItem(uiMenuItem1)`  

## 3. Getting the menu to work
You have successfully created a menu and added a item to it.  
Now you just need to put the following things in its corresponding methods:
* **NativeUI.Menu.ProcessController()** goes into your Tick method.
* **NativeUI.Menu.ProcessDrawing(e)** goes into your PerFrameDrawing method.
* **NativeUI.Menu.ProcessKeyPress(e)** goes into your KeyDown method.  

If you want to capture the key presses earlier then the menu, put **NativeUI.Menu.ProcessKeyPress(e)** at the end of your KeyDown method.

## Example script
You can view our example script [here](https://github.com/ClonkAndre/NativeUI-IV/blob/main/Example.cs).