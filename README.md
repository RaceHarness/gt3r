# gt3r

3D model files of the Porsche 911 GT3 R (992) as it appears in iRacing, for livery work.

The model is **not the sim's own model**. Its surface was rebuilt from UV readbacks: test paints loaded in the
iRacing Paint Shop and read back from screenshots. It covers the painted surface only (no glass, wheels or
interior), and it is an experiment: expect gaps and small errors at panel edges.

## Files

- `outline_v4/gt3r_outline_model.glb`: the model, version 4, with its texture inside. One mesh per island of the
  paint template (104). Import in Blender with File > Import > glTF 2.0.
- `outline_v4/gt3r_outline_model.obj` and `.mtl`: the same model as OBJ. Axes: Y up, -Z forward, as Blender's OBJ
  import assumes; in Blender this gives X to the nose, Y to the car's left, Z up. Units are metres. The `.mtl`
  names a texture that is not in this repository; use the GLB for a textured model, or assign your own paint.
- `honeycomb/honeycomb_v2.blend`: a Blender scene (made with Blender 5.3) of the car with a honeycomb wrap, its
  decals, spec map and materials packed in the file.

## Texture coordinates

The UVs are those of iRacing's paint template for this car (2048 x 2048), so a paint made for the car can be put on
the model as its base colour texture.

## Trademarks

Porsche, iRacing and the sponsor and series marks on the decals in the Blender scene belong to their owners. This
repository is not affiliated with or endorsed by any of them.
