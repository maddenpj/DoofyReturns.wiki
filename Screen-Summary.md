## Just what the heck is a screen

As mentioned, screens are a libgdx built-in manager of what's getting drawn on the screen. _Veryyyy useful._

Typical use cases (pulled from a random gdx repo I have)

* `GameScreen.scala`
* `ExpositionScreen.scala`
* `LevelTransitionScreen.scala`
* `PauseScreen.scala`
* `TitleScreen.scala`
* `WinScreen.scala`

## Yea but, where do they come from??

I added a new `GameApplication.scala` that's the new core application class. This guy reads the `screen` from your `~/.prefs/com.pensi.doofy` file and launches it. 

## Ok but what happened to `DoofyReturnsGame.java`?! Is he dead 😨 

Of course not!, He's just been converted to a `Screen`

## How can it help me?

Well now you can make your own screen to test out loading tiled maps or heck, whatever you want! 

I added a screen that just renders that background pic and scrolls it, but you can use it as a reference for adding new screens.

[TestScreen.scala](https://github.com/maddenpj/DoofyReturns/blob/master/core/src/scala/com/mygdx/game/screen/TestScreen.scala)

