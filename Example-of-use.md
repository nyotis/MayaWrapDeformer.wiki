_from built_in_wrap.cpp_

=- Load the skinShapeDeformer.bundle (in skinShape_inspired_wrap)
select property
Sript Editor -> Load Sript skinShapeDeformer.mel
skinShapeDeformer

=- How built-in wrap deformer works
Draw cube (deformed target) then sphere (src/influence)
select cube then sphere

select -r pCube1 ;        (deformed target)        HIGH-RES
select -tgl nurbsSphere1 ; (src/influence)  LOW-RES
CreateWrap;
deformer -type wrap pCube1;  // deformer -type skinShapeDeformer pCube1;
// Result: wrap1 //

select -r nurbsSphere1 ; // vertices on sphere
cube will be deformed 

   Channel Box:

   - nurbsSphere1 (transform)

   SHAPES
     nurbsSphereShape1

   INPUTS
     makeNurbSphere1

   OUTPUTS
     wrap1

   - pCube1 (transform)

   SHAPES
     pCubeShape1

   INPUTS
     wrap1
     tweak1
     polyCube1
  

=- deformer -type CustomWrapDeformer

BUilt-in Wrap -> Select at least one surface and one influence object. 
	
The Wrap Deformer: [Docs] The Wrap Deformer basically allows you to deform a
mesh with an internal mesh or 'muscle',  much like the sculpt deformer, with the
exception that the points on the mesh are fixed to the object they are wrapped
to.  Creating a fusiform flexing motion is simalar to what you see to the left
by tapering at the ends of a NURBs sphere and  cause the other end to bunch up
(with a blendshape) will cause the surrounding points to be deformed in a
similar manner.  The gif at left looks odd because the arm is not bending, but
it is easier to see this way. The NURBs objects you use as  wrap deformer
objects can be soft bodies, that jiggle, and are effected by gravity. The
possibilities are limitless, just  as long as your deformation order is set up
correctly. The more isoparms your NURBs muscles have, the more areas will be
'glued' to the wrapped mesh.

Wrap deformers calculate the entire mesh, and are very RAM and processor
intensive. Erick Miller and Paul Thuriot released  the skinShapeDeformer with
their Maya Techniques | Custom Character Toolkit DVD -was available from Alias
for $130.

** This deformer behaves like a wrap deformer with paintable weights: it only
computes the local Control Vertices speeding up the calculation up to 10x. 
Main app -> rigging for production use.

Alias Character Creation Toolkit and Hyper Real Body Setup Master Classes These
were Maya Master Classes presented in 2004 by Paul Thuriot and Erick Miller and
are an indispensable tool for Character TDs. On the DVDs you can find a
fusiform and multi-belly muscle creator much like the freely available cgMuscle
toolkit (which was patterned off the CCT in the beginning), and the
skinShapeDeformer which acts as a wrap deformer, but  only affects/calculates
local points; saving resources and memory.


















