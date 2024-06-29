## WHAT IS A XelTween?
XelTween is a TweenService function that really only simplifies how TweenService works.

## HOW DO YOU USE A XelTween?

first you add the XelTween to your Script with `local XelTween = require(game.ReplicatedStorage.Xel.XelTween)`.

after that, use the `XelTween:Tween()` function, read below on what the function does.

## WHAT DOES THE FUNCTION DO?

This function uses 4 parameters (or 4 variables or whatever)

### Object : Dynamic
This is meaning what object you'll be tweening. We will use a Frame for this example. so it'll look like `script.Parent.Frame`

### Value : Array<Dynamic>
This is meaning what our value will be to tween from one to another, We will use Rotation, so it'll look like `{Rotation = value}`

### Duration : Float
This is our duration, this is showing how long it'll take for us to complete the tween. We will use 3.

### Options : Array<Dynamic>
This is the fun part, There are Sub Options in our Array, I'll teach you what they do

### Ease : String
This is our eases, take a look in [EasingStyle](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) for a better understanding on how Easing works! We will use Sine, but I want it to be out, so we will write it as `ease = "sineOut"`, you can read here for all returnable eases.

### Start Delay : Float
This is another duration, but this is telling us how long we have to wait before the tween begins, I don't want a wait so we won't need one. if you want one, it'll be written as `startDelay = value`

### Typee : String
Now I am not sure how this works, This is a work in progress one, all I can say is there is a loop, we don't want a loop, but If you wish, it'll be written as `typee = "LOOPING"`

### On Complete : Function
This is basically what happens after the tween, i want a new tween so we will write this as `onComplete = function() twenShit end`

### Conclusion
Yay! we now learned how XelTween's work! let's combine what we wrote together!

```lua
local XelTween = require(game.ReplicatedStorage.xel.XelTween)
function start()
   XelTween:Tween(script.Parent.Frame, {Rotation = 0}, 3, {ease = "sineOut"})
end
XelTween:Tween(script.Parent.Frame, {Rotation = 40}, 3, {ease = "sineOut", onComplete = start})
```

Woah! It looks so much cleaner, but wait! What about XelTween:Play()?

That's the best part, You don't need to, it does everything for you!

