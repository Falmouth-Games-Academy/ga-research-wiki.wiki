##The Graphics Pipeline

###1.Vertex Operations
This is where the input primitives are formed from individual vertices. In addition they are transformed into screen space and shaded.

###2. Primitive Assembly 
The vertices are assembled into triangles, the fundamental hardware-supported primitive in today's GPUs.

###3. Rasterization
Rasterization is the process of determining which where each triangle equates to in screen space.A primitive called a "fragment" is created at the location of the pixel that the triangle covers. As a result some pixels colour fragment may be calculated many times from different fragments.

###4. Fragment Operations
"Using colour information from the vertices and possibly fetching additional data from global memory in the form of textures (images that are mapped onto surfaces), each fragment is shaded to determine its final colour. Just as in the vertex stage, each fragment can be computed in parallel. This stage is typically the most computationally demanding stage in the graphics pipeline."

###5. Composition
Fragments are assembled into a final image with one colour per pixel, usually by keeping the closest fragment to the "camera for each pixel location."

References:
 J. D. Owens, M. Houston, D. Luebke, S. Green, J. E. Stone, J. C. Phillips, "GPU computing", Proceedings of The IEEE, vol. 96, no. 5, pp. 879-899, May 2008.

* [[Home]]