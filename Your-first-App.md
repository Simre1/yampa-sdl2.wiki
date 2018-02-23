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
First, have a look at the camera. It works how you would expect it to.
```haskell
myCamera :: Camera
myCamera = Camera
  { cPos = V2 0 0
  , cSize = V2 800 600
  }
```
It determines which objects are shown on the screen by setting the viewport. Instead of moving all objects, you can translate the _cPos_. If you want to zoom in or zoom out, editing _cSize_ is the way to go.

The shape I want to render is a filled, blue circle at the position (0,0) and with a radius of 100 on a white background.
```haskell
blueCircle :: RenderShape
blueCircle = RS
  { shapeCentre = V2 0 0
  , shape = Circle 100 (Filled blue)
  , zIndex = 1
  }

whiteBackground :: RenderShape
whiteBackground = RS
  { shapeCentre = V2 0 0
  , shape = Rectangle (V2 800 600) (Filled white)
  , zIndex = 0
  }
```
Other shapes which are currently supported are:
```haskell
Rectangle
  { rectSize :: V2 Double
  , colour :: ShapeColour
  }

Triangle
  { pointA :: V2 Double
  , pointB :: V2 Double
  , pointC :: V2 Double
  , colour :: ShapeColour  
  }

Image
  { size :: V2 Double
  , sourceRect :: Maybe (V2 Double, V2 Double)
  , imgPath :: String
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
                 , objects = [whiteBackground, blueCircle]
                 }
               , sound = []
               , shouldExit = False
               }
```

Now you can start the app! If a blue circle appears, congrats!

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
                 , objects = [whiteBackground, blueCircle]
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
  { shapeCentre = V2 0 0
  , shape = Circle 100 (Filled blue)
  , zIndex = 1
  }

whiteBackground :: RenderShape
whiteBackground = RS
  { shapeCentre = V2 0 0
  , shape = Rectangle (V2 800 600) (Filled white)
  , zIndex = 0
  }
```