Welcome to the VimPetrify wiki!

- [ ] Roadmap
- [ ] Project map

## Classes
### Graphic_PetrifiedPawn
To create a same statue of a pawn's portrait (whole body)
### PetrifiedPawnStatue
To link the `Thing` together with the pawn. We need to keep the reference, and maintain them on the world map afterwards.
### PetrifiedPawnsTracker
used by `PetrifiedPawnStatue` to keep reference. We may have to pay attention and watch if it's working after save & load.

## Deprecated
### PawnInvisible
Not being used currently. It vanishes the pawn from being rendered.
### PetrificationExterior_old
Another approach to create a same statue of a pawn. It `harmony` patches the rendering procedure, which is very hard to code.
If needed, we may need to restart on that direction.
