Status: 
Currently the plug-in is compiled and linked properly (I get no warnings, 
I compile with all warning activated). 
(Maya does not throw errors, it just returns a error status*. That means one 
needs to check the status of each and every maya function, but this is just a 
alternate implementation of throwing errors. A segmentation fault is not really 
up to maya, once you segfault you get killed by the operating system).

// setenv MAYA_DEBUG_NO_SIGNAL_HANDLERS 1
 maya -d gdb
    
 r
 
 b

b PFWrapDeformer.cpp:294
b PFWrapDeformer.cpp:514
b PFWrapDeformer.cpp:403
b PFWrapDeformer.cpp:168
b PFWrapDeformer.cpp:530
b PFWrapDeformer.cpp:140

( break w/ file_name: line_num -> b PFWrapDeformer.cpp:64
  or 
  break w/ class_name: function_name
)

- compile

g++ -c -D_BOOL -DREQUIRE_IOSTREAM -DLINUX -fPIC -I/Applications/Autodesk/maya2011/devkit/include/maya -fno-strict-aliasing -Wno-deprecated -fPIC -g -Wall CustomWrapDeformer.cpp -o .build/local/CustomWrapDeformer.o

g++ -shared -Wl,-soname,CustomWrapDeformer-1.0.so -o .build/local/CustomWrapDeformer-1.0.so.0 .build/local/CustomWrapDeformer.o  -Wl,-Bdynamic -L/apps/autodesk/maya2011sp1/lib -lOpenMaya -lOpenMayaUI -lOpenMayaAnim


cp .build/local/PFWrapDeformer-1.0.so /home/nikos/devinstall/addons/fedora13/maya2011sp1/plugins//PFWrapDeformer-1.0.so

cp .build/local/PFWrapDeformer-1.0.so.0 /home/nikos/devinstall/addons/fedora13/maya2011sp1/plugins//PFWrapDeformer-1.0.so.0
cp .build/local/PFWrapDeformer-1.0.so.0 /home/nikos/devinstall/addons/fedora13/maya2011sp1/plugins//PFWrapDeformer-1.0.so


- load plug-in

   select Sphere
   deformer -type PFWrapDeformer;
   connectAttr pCubeShape1.outMesh PFWrapDeformer1.input_poly;