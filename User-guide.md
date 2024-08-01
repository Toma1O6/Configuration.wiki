This configuration aims to be as user friendly as possible - and this effect is mostly achieved by it's GUI design and availability.

## Opening mod config GUI
_This will work only for mods which implement this config library (or any other config library with GUI support)!_
### Fabric
In order to access GUI config in Fabric, you need to have the [ModMenu](https://www.curseforge.com/minecraft/mc-mods/modmenu) mod installed. This mod adds mod button into main menu.

So navigate into Mods, select the mod you want to change and you should see options button appear on the right side of your screen. Click on that and you will be taken into configuration GUI

### Forge / Neoforge
Both these modloaders add the Mods button by default - so again, open the Mods menu, select the mod to configure and click on Config button located on the left bottom side of your screen.

## Navigating the GUI
The GUI consists of 3 main parts - Header, Content and Footer

### Header
Just the config / subcategory display name

### Content
Most of the page will be filled with config entries - each entry is composed of `display name`, `input` and `controller buttons`.
When hovering over the config entry, additional description will be rendered as a tooltip (as long as there is any description on the config value). The Input part can be either state button (for simple Enabled/Disabled entries), input box (for text, numbers), slider (numbers) or button (to open subcategory).

Each entry will have 2 controller buttons - `Revert` and `Revert to default`. `Revert` button is active only when the config value is changed, but not saved (italic text for entry display name) and clicking on this button will discard the unsaved change for the specific config entry. <br>
And revert to default will obviously revert the currently set value to default value defined by mod author.

#### Warnings and errors
When editing the values in the config GUI, you may encounter various issues when you input an invalid value - for example number outside the allowed range and so on.

#### Change restrictions
Another issue you may encounter while playing on server and trying to update the config is that some values may be grayed out - this usually means that you are currently using config value forced by server or just that the config value cannot be changed while in game.

### Footer
And the last part of every config GUI is footer with some global control buttons and navigation buttons.

On the left bottom side you should have `Save & Exit` button (or also `Back` while in subcategory) which will save the config and return you back to main menu (you can also use `Esc` key as shortcut).

On the right bottom side will be 3 buttons - `Revert`, `Revert to default` and `Apply`. The first 2 buttons operate the same way as on config entries, but affect entire config file. And the apply button simply saves the currently made changes

***

And that is pretty much it, if you have additional questions you can contact us on our [Discord server](https://discord.gg/WEFYxwS8E3)