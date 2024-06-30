## WHAT IS A XelSound
it just plays a sound.

## HOW DO YOU USE IT
first you have to create your sound using `XelSound:MakeSound()`

to play your sound, use `XelSound:PlaySound()`

if you want to change or get a property, use `XelSound:SetProperty()` or `XelSound:GetProperty()`

## PARAMS FOR MakeSound
### Name : String
This is our name, this is what will be what we will call when our sound is being made.

### Sound ID : AssetID
This is our Asset ID, to find your Asset ID, go to your toolbox, [dashboard](https://create.roblox.com/dashboard/creations?activeTab=Audio), or if uploaded through studio, Asset Manager.

In your Toolbox, right click on the sound you want, then click "Copy Asset ID"

In your Dashboard, find your sound, find the 3 little dots at the right side of your sound, then click on it, there sound be a option for you to Copy your Asset ID, if so, click "Copy Asset ID"

(dont have a example for Asset Manager but should be the same as ToolBox)

your assetID may look like "rbxassetid://id", at the moment, you'll need to remove the "rbxassetid://" and only keep the numbers.

### Volume : Number
the volume.

### Parent : Instance
what it'll go to