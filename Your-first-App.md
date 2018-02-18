This tutorial will show you how you can draw some basic shapes.

> Note: This tutorial assumes basic knowledge of Yampa and the arrow notation

# Imports & Language Extensions

First and Foremost, add the following imports. They are the only thing you will ever have to import to use this library.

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
main = do
  backend <- sdlBackend defaultBackendConfiguration
  mainLoop backend mainSF

mainSF :: SF AppInput AppOutput
mainSF = undefined
```

That's pretty much all the boilerplate you need. _sdlBackend_ sets up SDL for you and _mainLoop_ will run the Yampa loop (with _reactimate_).

_mainSF_ is the main signal function which will take care of what the app does and how it looks like.

# mainSF
You can draw something by defining the AppOutput.

```haskell
mainSF = proc _ -> do
  returnA -< AppOutput 
               { graphics = undefined
               , sound = []
               , shouldExit = False
               }
```

_graphics_ looks like this.
```haskell
data Graphics = Graphics
  { camera :: Camera
  , objects :: [RenderShape]
  }
```
First, there is a camera. It works rather similar to cameras in other game engines.
```haskell
myCamera :: Camera
myCamera = Camera
  { cPos = V2 0 0
  , cSize = V2 800 600
  }
```
It determines which objects are shown on the screen. Instead of moving objects, you can translate the _cPos_. If you want to zoom in or zoom out, editing _cSize_ is the way to go.

The shape I want to render is a filled, blue circle at the position (0,0) and with a radius of 100.
```haskell
blueCircle :: RenderShape
blueCircle = RS
  { shape = Circle (V2 0 0) 100
  , colour = Filled blue
  , zIndex = 0
  }
```
Other shapes which are currently supported are:
```haskell
Rectangle
  { shapeCentre :: V2 Double
  , rectSize :: V2 Double
  }

Triangle
  { shapeCentre :: V2 Double
  , pointA :: V2 Double
  , pointB :: V2 Double
  , pointC :: V2 Double
  }
```
If you want an unfilled shape, just use ``Unfilled blue`` instead of ``Filled blue``.
Regarding the colour, you can [create your own RGB color](https://www.stackage.org/haddock/lts-10.5/colour-2.3.4/Data-Colour-SRGB.html) or use [one of these](https://www.stackage.org/haddock/lts-10.5/colour-2.3.4/Data-Colour-Names.html).

The last step is to update our mainSF.
```haskell
mainSF :: SF AppInput AppOutput
mainSF = proc _ -> do
  returnA -< AppOutput
               { graphics = Graphics
                 { camera = myCamera
                 , objects = [blueCircle]
                 }
               , sound = []
               , shouldExit = False
               }
```
Now, the application should work and a blue circle should appear.

![Screenshot](https://github.com/Simre1/yampa-sdl2/blob/master/examples/blue-circle.png)

# The finished app

Here is a complete version of the code.

```haskell
{-# LANGUAGE Arrows #-}

import FRP.Yampa
import YampaSDL2

main :: IO ()
main = do
  backend <- sdlBackend defaultBackendConfiguration
  mainLoop backend mainSF

mainSF :: SF AppInput AppOutput
mainSF = proc _ -> do
  returnA -< AppOutput
               { graphics = Graphics
                 { camera = myCamera
                 , objects = [blueCircle]
                 }
               , sound = []
               , shouldExit = False
               }

myCamera :: Camera
myCamera = Camera
  { cPos = V2 0 0
  , cSize = V2 800 600
  }

blueCircle :: RenderShape
blueCircle = RS
  { shape = Circle (V2 0 0) 100
  , colour = Filled blue
  , zIndex = 0
  }
```