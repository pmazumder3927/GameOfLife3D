# GameOfLife3D

https://user-images.githubusercontent.com/24500086/138203615-27b69ca0-ed24-40cb-aaf4-22f31af1608c.mp4

a haphazard implementation of conway's game of life in 3 dimensions.

**video not playing? [watch the preview clip](Previews/5d8add09451e42e477a3fcaa0fc82982.mp4)** (7 seconds, in this repo)

- a 32×32×32 block of cubes, randomly filled at startup, each one counting its 26 neighbours
- rules nudged for 3D: a live cell survives on 6 to 9 neighbours, a dead one comes alive on 9 or more
- fly through it with WASD and the mouse, click a cube to see its neighbour count, or press `T` and edit cells by hand

## quickstart

```bash
git clone https://github.com/pmazumder3927/GameOfLife3D.git
# open the folder in Unity (made with 2020.3.20f1) and load Assets/Scenes/1.unity
# press Play, hit Esc to free the cursor, then click "Next Generation"
```

## controls

| input | what it does |
|---|---|
| `W` `A` `S` `D` | fly |
| `Space` | go up |
| mouse | look around |
| `Esc` | lock / unlock the cursor |
| left click | select a cube and show its neighbour count |
| `T` | toggle build mode |
| left click (build mode) | remove the cube you clicked |
| right click (build mode) | add a cube next to the face you clicked |

## where things are

- `Assets/Scripts/Game.cs`: the grid, the neighbour count and the rules
- `Assets/Scripts/Cell.cs`: one GameObject per cell, all 32,768 of them
- `Assets/MouseLook.cs`, `Assets/move.cs`: camera, selection and build mode
