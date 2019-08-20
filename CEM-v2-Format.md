
# The CEM v2 File Format

CEM is the model file format used in Empire Earth.

## The Header

CEM files start with a header, including the magic number, version, and model data as well as general model data.

| Type   | Name          | Description
| ------ | ------------- | ----- 
| u32    | magic number  | Should always match `0x464D5353`, or `SSMF` in little endian.
| u16    | major version | Should always match `2`.
| u16    | minor version | Should always match `0`.
| u32    | triangles     | How many triangles the model has in the largest LOD level.
| u32    | vertices      | How many vertices the model has in each frame
| u32    | tag points    | How many tag points the model has in each frame
| u32    | materials     | How many materials the model has, must be at least 1
| u32    | frames        | How many frames the model has, must be at least 1
| u32    | child models  | How many children models this file has
| u32    | lod levels    | The number of levels of detail this model has, must be at least 1
| string | name          | The model's name, usually just "Scene Root" by default.
| point3 | center        | The center of the bounding box that contains every vertex in the model

### Points and Vectors
Points, otherwise known as point3, represent a 3D point in space.

| Type   | Name          | Description
| ------ | ------------- | ----- 
| f32    | x             | X coordinate in space
| f32    | y             | Y coordinate in space
| f32    | z             | Z coordinate in space

Vectors (vector3) have the same format.

## The Indices

Each level of detail contains a list of triangles, where each triangle is defined by 3 `u32`s  representing each vertex index.  This corresponds to the concept of [index buffers](https://www.opengl-tutorial.org/intermediate-tutorials/tutorial-9-vbo-indexing/) in computer graphics.

Organization:

* A single level of detail
	*	u32: number of triangles in this level of detail
	*	array of u32: the indices for each triangle, has a length of `triangle count * 3`
* Another level of detail
	* the number of LODs corresponds to the count in the header

## The Materials

Next, the CEM file has an array of materials, with the number of materials specified in the header.

> Important note! You MUST add vertex_offset to each of the indices in the corresponding triangles of each LOD level or else the parsed model will look very broken!

| Type   | Name          | Description
| ------ | ------------- | ----- 
| string | name          | The name of the material.
| u32    | texture index | The index of the texture used by this material
| array  | triangle selections | An array of `(u32 offset, u32 len)` pairs for each LOD level.
| u32    | vertex offset | The number to add to each triangle's vertex index
| u32    | vertex count  | The number of vertices that this material applies to
| string | texture name  | The name of the texture used by this material

## Tag Point Names

After the materials the CEM file has an array of strings corresponding to each tag point, giving each tag point a name.

## Frames

This is the most important part of the file, containing all the vertex data. CEM files use frame based animation (also known as mesh deformation animation) meaning that instead of having a system of formal bones, animations are created by simply changing the vertices and tag points that the model uses.

| Type   | Name          | Description
| ------ | ------------- | ----- 
| vertex array | vertices      | The frame's vertices
| point3 array | tag points | Positions of each tag point
| 4x4 matrix  | transform | The matrix used to transform the vertices before rendering. Usually the identity matrix.
| point3 | lower bound | Minimum values for each coordinate, forms the bounding box
| point3 | upper bound | Maximum values for each coordinate, forms the bounding box
| f32    | radius squared | Contains the maximum distance from the center point to any vertex, **squared**.

### Vertices

Each vertex contains position, normal, and texture data.

| Type    | Name          | Description
| ------- | ------------- | ----- 
| point3  | vertex        | The position of this vertex in space
| vector3 | normal        | The normal vector for this vertex, used for lighting
| point2  | texture       | Contains the texture coordinate of this vertex. The material defines which texture this refers to. U (x) and V (y) are within the range 0.0 and 1.0. Note that you may need to flip the V coordinate with the expression `1.0 - v`.

### Matrices

4x4 matrices are used to transform vertices. Not entirely sure whether this is column major or row major, but if it's the identity matrix it can be ignored.

The format is an array of 16 `f32`s corresponding to each element.