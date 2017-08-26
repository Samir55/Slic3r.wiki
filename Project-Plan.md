# Summary
Slic3r doesn’t support in the meantime reading or writing 3MF format. According to 3MF consortium website, 3MF is generally smaller than other comparable 3D formats where transforms and object references are supported. 3MF has an advantage over the STL format since STL doesn’t contain color or material/property and also it doesn’t have mesh topology which in turn results in larger file size.

# Project Goals
Implement Fully Functioning Read/Write interface for 3MF format and allow format conversion(STL, OBJ, AMF) .

# Project Description

The 3MF format uses The Open Packaging Conventions (OPC) storing a combination of XML and non XML files. Zip libraries can be used to open and create OPC files.

## 3MF Document Format

* The 3MF Document format represents a 3D model which represents one or more object descriptions in a markup format. It contains all the necessary information to generate a physical object through additive manufacturing or subtractive manufacturing. 

* The 3MF Document format uses a ZIP archive for its physical model. 

* The 3MF Document format includes a well defined set of parts and relationships, each fulfilling a specific purpose in the document. The format also extends the package features including digital signatures and thumbnails.

## Parts and Relationships  
* The packaging conventions described in the Open Packaging Conventions (OPC) specification can be used to carry any payload. **A payload** is a complete collection of interdependent parts and relationships within a package. 
* The payload in 3MF Document 3D object definition and its supporting files is called the 3D payload and it has a 3D Model root part.

### 3D Payload
It’s a payload that contains 3D Model root. There can be more than one 3D payload but there is only one primary 3D payload.

### 3D Parts and Payload Relationships
* **3MF Document StartPart relationship** is a specific relationship to identify the root (3D Model part) of the 3D payload. **The primary 3D payload root** is the 3D Model part referenced by the **3MF Document StartPart relationship** to find the primary 3D payload in the package. 

* The payload includes the full set of parts required for processing the 3D Model part and all content to be used to manufacture an object described in the #D payload must contained in the 3MF Document.

* Parts included in the 3D payload are explicitly linked to the 3D payload root by relationship.

The parts found in 3MF Document:
![](http://i.imgur.com/zhOODha.png)

A typical 3MF Document:
![](http://i.imgur.com/obLq4HX.png)

### 3D Model Part
* The 3D model part contains definitions of one or more objects to be fabricated. 
* The 3D Model part is the only valid root of a 3D payload.
* The 3D Model has 2 sections: a set of resource definitions that include objects and materials, as well as a set of specific items to actually build.  

## 3MF to Slic3r::Model Mappings
* Object -> ModelObject.
* Mesh -> ModelVolume.
* Triangles -> TriangleMeshes in ModelVolumes.
* Objects in Build items elements (The output) -> ModelInstances.

## What Should Slic3r support?
* Model element metadata.
* Model resources element including meshes and volumes. 

## What would not Slic3r support?
* 3MF Materials. They are not useful in our case . 3MF materials are found at the object level and at the triangle level but not found at the volume level.
* Digital signatures.
* PrintTicket.
* Thumbnail (as the file may be read from other supported formats where there are no thumbnails available).

# Milestones
1. Implement the write function.
2. Implement the read function.
3. Test suites for read and write funtions and further improvements.

# Deliverables
## Community Bonding Period
#### May 4th - May 29th
* Prepare the coding environment & Create a blog.
* Reread More about 3mf Specification.
* Study XML structure.
* Examine Slic3r::Model, Slic3r::TriangularMesh classes. - Examine Slic3r::IO.
* Study how to incorporate the used libraries and make sure all platforms are fully
supported.
## First Milestone
#### May 30th - June 4th*
* Add --export-3mf option to Slic3r command line interface.
* Create the TMF class in Slic3r::IO.
* Write the Metadata for Model (to be added in the Model class as a data member).

#### June 5th - June 10th*
* Write Model Materials.

#### June 12th - June 17th*
*  Write Model Objects.
*  Write Model Volumes.

#### June 19th - June 25th,  End of Phase 1
* Write the Slic3r custom config in <slic3r:metadata> element.
* Write < Build > element having ModelInstances.
* Test the function and fix any bugs or errors.

## Second Milestone:
#### June 28th - June 2th,  Begin of Phase 2
* Create the 3MF XML Parser struct.
#### July 3rd - July 7th
* Read Model Metadata.
* Read Model Materials in \<resources\> elements. 
* Read Model Volumes.
#### July 10th - July 14th
* Read Model Instances in the \<Build\> element.
* Read Slic3r custom config in \<slic3r:metadata\> element.
#### July 17th - July 21th,  End of Phase 2
* Complete anything unfinished.
* Fix any bugs.

## Third Milestone:
#### July 29th - July 30th,  Begin of Phase 3
*  update the classes or functions that are required to integrate the read/write
functionality to the GUI.
#### July 31st - August 6th
* Prototype and implementation for the read function test suite.
#### August 7th - August 13th
* Fix bugs and test for any other potential bugs.
* Prototype and implementation for write function test suite.
#### August 14th - August 19th
* Fix bugs and test for any other potential bugs.
* See if anything could be improved or if extra functionalities could be added (May be extended after GSoC)
#### August 21st - August 29th,  Including the Final Week
*  See if anything could be improved or if extra functionalities could be added.

[The timeline is subject to change after discussion with the mentors].

# Time Availability:
I will stick to the 40 hours/week availability although there would be final exams in the weeks denoted by * in the previous schedule.

# Future Development (May be after GSoC):
● Support Slicing encoding. 
* The 3MF slice extension allows storing low-level printer data to be stored in the 3MF package. The Models are stored as 2D stacks beside their 3D meshes. Due to the large sliced data, it can be stored in separate XML document in the same package.
 