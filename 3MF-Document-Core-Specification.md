## Some Basic Definitions
**3MF Document.** The digital manifestation of an OPC package that contains a 3D payload that conforms with the 3MF specification. 

**Editor.** A software, service, or device that both reads in and writes out 3MF Documents, possibly changing the content in between. 

## 3MF Document Format

The 3MF Document format represents a 3D model which represents one or more object descriptions in a markup format. It contains all the necessary information to generate a physical object through additive manufacturing or subtractive manufacturing. 

The 3MF Document format uses a ZIP archive for its physical model. The Open Packaging specification describes a packaging model. The 3MF Document format includes a well defined set of parts and relationships, each fulfilling a specific purpose in the document. The format also extends the package features including digital signatures and thumbnails.

## B. Parts and Relationships  
Figure 1: A typical 3MF Document.

Here are a table of 3MF Document parts:
Table 1:  3MF Document parts.

### 3D Payload
It’s a payload that contains 3D Model root. There can be more than one 3D payload but there is only one primary payload. 3MF Document StartPart reference relationship is a relationship to identify the primary (root) 3D payload.
### 3D Model Part
The 3D model part contains definitions of one or more objects to be fabricated. 
The 3D Model part is the only valid root of a 3D payload.
The 3D Model has 2 sections: a set of resource definitions that include objects and materials, as well as a set of specific items to actually build.  
Thumbnail Part
Thumbnails are small images that represent the content of the entire 3MF Document.
Thumbnails part must be in JPEG or PNG format.
PrintTicket Part
It provide user intent and device configuration information to printing consumers. 
C. A PrintTicket can be attached only to a 3D Model part and each 3D Model part must attach no more than one PrintTicket.
3D Models
Coordinate Space
Coordinates are based on the right hand coordinate space. Origin is at the bottom front left corner of the device’s output field (i.e. print bed), with the x-axis increasing to the right of the output field, the y-axis increasing to the back of the output field, and the z-axis increasing to the top of the output field. 









Relative Directions and Measurements
Top —> The XY plane at the maximum printable Z value.
Bottom —> The XY plane at the minimum (Zero) printable Z value.
Right —> The ZY plane maximum printable X value.
Left —> The ZY plane at the minimum (Zero) X value.
Back —> The XY plane at the maximum printable Z value.
Front —> The XY plane at the minimum (Zero) printable Z value.
 
3D Matrices





This matrix shouldn't be singular or nearly singular.
The first 3 columns are only provided the forth one has fixed values 0.0 0.0 0.0 1.0.
The model after transformation should have a positive volume and should be located in the positive octant of the coordinate space.
3D Model
 
The <model> element is the root element of the 3D Model part in the 3D payload. There exists only one model in a 3D Model part.
A model may have 0 or many child metadata elements.
Example in XML 
<model unit=“millimeter” xml:lang=“en-US”> 
	<metadata name”Title”> Tree </metadata>
	<resources>  // A list of all resources (meshes, volumes, objects) (We’ll talk about this element later)
	</resources>
	<build> // A list of the objects that should actually be manufactured.
	<build>
</model>