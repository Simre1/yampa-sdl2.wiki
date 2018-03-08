This tutorial will show you how you can draw some basic shapes.

> Note: This tutorial assumes basic knowledge of Yampa and the arrow notation

# Imports & Language Extensions

First and Foremost, add the following imports.

```haskell
import FRP.Yampa
import YampaSDL2
```
Next, add this GHC language extension at the top of your file.
```haskell
{-# Language Arrows #-}
```
# Bootstrap your app
```haskell
main :: IO ()
main = defaultLoop mainSF

mainSF :: SF AppInput AppOutput
mainSF = undefined
```
# mainSF
You can draw something by defining the AppOutput.

```haskell
mainSF = proc _ -> do
  returnA -< output 
               (render myCamera [blueCircle, whiteBackground])
               []
               False
```

## Camera

First, have a look at _myCamera_. It sets the viewpoint and can be used to move around the scene and to zoom in or out.
```haskell
myCamera :: Camera
myCamera = camera (V2 0 0) (V2 800 600)
```
The first argument sets the center and the second the size of the camera.

## RenderObjects

_blueCircle_ and _whiteBackground_ are both RenderObjects. To create one, use the helper functions _rectangle_ and _circle_.

```haskell
blueCircle :: RenderObject
blueCircle = circle (V2 0 0) 100 (Filled $ blue `withOpacity` 1) 1

whiteBackground :: RenderObject
whiteBackground = rectangle (V2 0 0) (V2 800 600) (Filled $ white `withOpacity` 1) 0
```
The first argument sets position, the second the size, the third the color and the last one the _zIndex_. RenderObjects with higher _zIndex_ will be drawn atop ones with lower _zIndex_.

If you want an unfilled shape, just use ``Unfilled`` instead of ``Filled``.
Regarding the colour, you can [create your own RGB color](https://www.stackage.org/haddock/lts-10.5/colour-2.3.4/Data-Colour-SRGB.html) or use [one of these](https://www.stackage.org/haddock/lts-10.5/colour-2.3.4/Data-Colour-Names.html).

## Stopping the app

If the program should quit, pass _True_ as the third argument to the _output_ function.

## Handling input

There are a number of signal functions which give you access to user input. One of them is _quit_, which fires an Event whenever the app receives the signal to stop.

To quit the app when the quit event occurs, adjust the mainSF:
```haskell
mainSF :: SF AppInput AppOutput
mainSF = proc input -> do
  shouldQuit <- isEvent ^<< quit -< input
  returnA -< output
    (render myCamera [blueCircle, whiteBackground])
    []
    shouldQuit
```

# Start the app!

Now you can start the app! If a blue circle appears, congrats!

![Screenshot](https://github.com/Simre1/yampa-sdl2/blob/master/examples/blue-circle.png)

# The finished programm

Here is a complete version of the code.

```haskell
{-# LANGUAGE Arrows #-}

import FRP.Yampa
import YampaSDL2

main :: IO ()
main = defaultLoop mainSF

mainSF :: SF AppInput AppOutput
mainSF = proc i -> do
  shouldQuit <- isEvent ^<< quit -< i
  returnA -< output
    (render myCamera [blueCircle, whiteBackground])
    []
    shouldQuit

myCamera :: Camera
myCamera = camera (V2 0 0) (V2 800 600)

blueCircle :: RenderObject
blueCircle = circle (V2 0 0) 100 (Filled $ blue `withOpacity` 1) 1

whiteBackground :: RenderObject
whiteBackground = rectangle (V2 0 0) (V2 800 600) (Filled $ white `withOpacity` 1) 0
```