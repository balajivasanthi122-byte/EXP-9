# EXP-9 - Static Structural Analysis of Simply Supported Beam Using 3DEXPERIENCE CATIA

### NAME : R. BALAJI
### REGISTER NUMBER : 212224080009
### SUBJECT : ADVANCED SOLID SURFACES
### SUBJECT CODE : 19ME571

# AIM
To perform a static structural finite element analysis (FEA) of a simply supported beam subjected to vertical loading using 3DEXPERIENCE CATIA and evaluate its deflection, displacement, and stress distribution.

# SOFTWARE USED
3DEXPERIENCE CATIA – Generative Structural Analysis Workbench

# PROCEDURE
1. Open 3DEXPERIENCE CATIA and select the Part Design or Wireframe and Surface Design Workbench. Create a new part for the beam geometry.

2. Create the beam using a rectangular cross-sectional profile or a line sketch for a 1D beam element. Specify the required beam length, cross-sectional width, and height or thickness, and save the .CATPart file.

3. Select the Apply Material option from the toolbar and choose a suitable material, such as Steel. Apply the material properties, including Young's modulus and Poisson's ratio, to the beam.

4. Navigate to Start → Analysis & Simulation → Generative Structural Analysis and select the Static Analysis option.

5. Define the mesh properties for the beam. For a 3D solid beam, generate an OCTREE tetrahedron mesh. For a 1D beam model, use the Beam Mesher and define the appropriate cross-section and beam properties.

6. Apply simply supported boundary conditions by defining a Pin or Hinge Support at one end of the beam. Restrict the required translational movements while allowing rotation about the bending axis.

7. Apply a Roller Support at the other end of the beam. Restrict vertical and lateral movements while allowing axial translation and free rotation.

8. Apply an external vertical force at the mid-span of the beam or a uniformly distributed load along the top surface in the downward direction.

9. Click the Compute option and select All or the required computation option. Run the solver to calculate the static structural response of the beam.

10. After completing the analysis, use the result visualization tools to display the Deformed Mesh, Displacement, and Von Mises Stress contours.

11. Examine the displacement and stress distribution. Verify that the deflection is minimum at the supported ends and maximum near the mid-span, and inspect the bending stress distribution along the beam.

12. Save the analysis results and the completed project.
    
# OUTPUT
<img width="718" height="408" alt="image" src="https://github.com/user-attachments/assets/f6db5b8e-a75a-4c2a-821b-af032cc7d4f6" />

# RESULT
Thus, the static structural finite element analysis of a simply supported beam under vertical loading was successfully performed using 3DEXPERIENCE CATIA Generative Structural Analysis. The displacement and stress distributions were evaluated, showing minimum deflection at the supports and maximum deflection near the mid-span.
