## LDraw Library

## Instance Type
The instance type controls how parts are instanced.

## Stud Type

## Resolution

## Gap Between Parts

## Scale
This controls the scale applied non-destructively to the scene on import. A scale value of 1.0 will use LDraw Units (LDUs) as Blender's unit of meters without any scaling applied. A value of 0.0004 will correspond to real world scale since 1 LDU is defined as 0.4 mm. The materials will be adjusted to have the same visual appearance for effects like subsurface scattering on import regardless of the chosen scale value.

## Additional Library Paths
It can sometimes be useful to add additional search paths such as when using custom parts. Any parts or submodels that can't be resolved in the LDraw library path will be searched in each of the additional paths in order.