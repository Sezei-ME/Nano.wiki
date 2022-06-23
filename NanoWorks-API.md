# NanoWorks
NanoWorks is the custom framework made for Nano's UI, which is basically an extension of the Instance table family: In the future, it will allow adding custom templates during runtime so you wouldn't need to add them manually.

### NanoWorks:NewAsset( assettype:string , options:table{customproperties:any?}? )
Returns: table{ self:Instance|string ; event?:RBXSignal? }

This is used in order to create new ~~UI~~ *literally any* instances we need for Nano.

Example;
```lua
NanoWorks:NewAsset( "button" , { Name = "A green button!" , Color = Color3.new(0,0.8,0) } );
--> {self = Instance (the button) ; event = button.MouseButton1Click};
```


### NanoWorks:CreateBubble( name:string? )
Returns: table{ self:Instance , Insert:function( asset:Instance? ) , AddAsset:function( assettype:string , options:table{customproperties:any?}? ) }

This is used in order to create these settings folders you'd see in the game settings. They make use of the :NewAsset() function. This is the first 'template' we use for the game-settings.

Example;
```lua
NanoWorks:CreateBubble( "This is a folder!" );
--> {self = Instance (the bubble) ; Insert = function(asset) ; AddAsset = function() }
```


### NanoWorks:FullClear( asset:Instance )
Returns: *void*

**THIS IS A DANGEROUS FUNCTION!** Use ClearFrame for UIs instead.

Clears an instance from all of it's children, with no checks.

Example;
```lua
NanoWorks:FullClear( script.Parent ); --> Will clear EVERYTHING in it, INCLUDING the script itself, which might cause script stopping / erroring.
```


### NanoWorks:ClearFrame( frame:Instance )
Returns: *void*

Clears an instance from all of it's UI-related children.

Example;
```lua
NanoWorks:ClearFrame( script.Parent ); --> Will clear anything that is UI on the script's parent, including TextLabels, Frames, ScrollFrames, etc. This will NOT clear scripts, numvalues, etc.
```