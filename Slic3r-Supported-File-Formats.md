:construction: This page is under construction :construction: 
# Slic3r Supported File Formats
Slic3r supports STL, OBJ, AMF formats. This document shows what each format carries and what is supported by Slic3r.

## STL
* Slic3r fully supports STL binary and Ascii files.
* STL doesn't support color, materials, metadata or other common CAD model attributes. Most of those attributes are not needed for 3D printing.

## OBJ
* Slic3r supports OBJ file formats.
* OBJ is a simple data format carrying the 3D geometry of the model (its vertices, vertex normals, meshes and UV position of each texture coordinate vertex)
* OBJ materials are stored in external .mtl files.

## AMF
* Slic3r supports AMF.
* AMF is by far better than STL, It can represent one object or more objects arranged in a constellation. Also, It can specify the material for each volume in an object. It contains metadata about the objects and other elements.

### AMF Simple Structure Example
This Example is a taken from the Wikipedia example but it's more simplified  
```xml
<?xml version="1.0" encoding="utf-8"?>
<amf unit="inch" version="1.1">  <!-- All elements should be contained in the <amf> element -->
  <metadata type="name"></metadata> <!-- Metadata element -->
  <object id="1"> <!-- Object element with identifier -->
    <mesh> <!-- Mesh inside an object -->
      <vertices> <!-- Mesh Vertices -->
        <vertex><coordinates><x>0</x><y>0</y><z>0</z></coordinates></vertex> <!-- A Vertex (x, y, z) coordinates -->
      </vertices>
      <volume materialid="1"> <!-- Volume having material with an identifier -->
        <metadata type="name">Hard side</metadata>  <!-- Metadata element -->
        <!-- Triangular Mesh consits of three vertices from the mentioned above in the mesh vertices elements -->
        <triangle><v1>2</v1><v2>1</v2><v3>0</v3></triangle>
      </volume>
    </mesh>
  </object>
  <material id="2">  <!-- Material element -->
    <metadata type="name">Hard material</metadata>
    <color><r>0.1</r><g>0.1</g><b>0.1</b></color>
  </material>
</amf>
```

### What AMF format carries
| | Supported in Slic3r |
| ------------- |:-------------:|
| Constellations | YES |
| Curved triangles | NO |
| Material | YES|
| Metadata | YES |


## References
[STL (file format) - Wikipedia](https://en.wikipedia.org/wiki/STL_(file_format))
[Wavefront .obj file - Wikipedia](https://en.wikipedia.org/wiki/Wavefront_.obj_file)
[Additive Manufacturing File Format - Wikipedia](https://en.wikipedia.org/wiki/Additive_Manufacturing_File_Format)
[3D printing file format cage match: AMF vs. 3MF - GrabCAD Blog](http://blog.grabcad.com/blog/2015/07/21/amf-vs-3mf/)

