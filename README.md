Point Cloud Generation Using Cartesian Points for Mesh-Free CFD:


About the Project:

This project was completed as part of my MSc Aerospace Engineering
individual project at the University of Leicester, under the supervision of
Dr Tao Zhang.

The project focuses on generating adaptive point clouds for mesh-free
Computational Fluid Dynamics (CFD). Traditional mesh-based CFD methods can
require significant time and manual effort to create a suitable mesh,
especially for complex geometries. Mesh-free methods avoid the need for a
conventional mesh, but they still require a well-distributed set of
computational points.

This project explores how Cartesian points can be generated and adaptively
refined near geometry boundaries, so that complex shapes are represented
accurately while keeping the total number of points efficient.


Contributors:

Akhil Anem — MSc individual project author
Dr Tao Zhang — Project supervisor

The full source code is not included in this README. Only the necessary
code information is summarised below to explain the project structure and
methodology. The complete code will be shared only with the supervisor's
permission.


Project Objectives:

Generate an initial Cartesian point cloud across the computational domain
Adaptively refine points near complex geometry boundaries
Use a quadtree structure to concentrate points where more detail is needed
Use Signed Distance Functions to identify boundary regions
Balance the point distribution to avoid overly dense or sparse regions
Apply March-to-Points refinement towards geometry surfaces
Compare point distributions at different refinement tolerances


Methodology:

A coarse, uniform Cartesian point cloud is generated across the domain.
A quadtree structure adaptively divides regions that require more detail.
Signed Distance Functions measure how close each point is to the
   geometry boundary.
Points near boundaries are refined further to capture the shape more
   accurately.
Grid balancing keeps the change in point density gradual between
   neighbouring regions.
March-to-Points refinement moves the refinement process closer to the
   geometry surface until the required tolerance is reached.


Necessary Code Information:

The implementation is written in Python. The main libraries used are:

import numpy as np
import matplotlib.pyplot as plt
from shapely.geometry import Point, Polygon
SciPy is also used for scientific computing support where required.


Main Code Components:

Component           Purpose
Node                Represents one quadtree region, storing its centre, refinement level, spacing, parent and child nodes
define()            Divides a node into four child nodes
delete()            Removes a node's division
PrintTree()         Prints the quadtree structure for checking
plotTree()          Plots leaf nodes coloured by refinement level
count_leaves()      Counts the current leaf nodes
save_leaves()       Collects all current leaf nodes
locate_points()     Checks whether points are within a given tolerance
balancing()         Balances neighbouring refinement levels, including 2:1 checks
march_to_point()    Refines recursively towards a target boundary point
sdf_polygon2()      Refines leaves close to a polygon boundary using Signed Distance Function logic


Simplified Workflow:

The following pseudocode summarises the necessary logic only. It is not the
complete source code:

create initial Cartesian point cloud
build quadtree over the domain

for each leaf node:
    calculate distance to geometry boundary using SDF
    if distance is within tolerance:
        refine the node

balance neighbouring refinement levels
apply March-to-Points refinement near the boundary
collect final leaf points
plot point distribution


Key Parameters:

Domain size — size of the computational region
Initial resolution — spacing of the first Cartesian point cloud
Geometry — circle, rectangle, triangle, ellipse, aerofoil or complex
  shape
Tolerance — controls how close refinement must get to the boundary;
  tested from 1 down to 0.001
Maximum refinement level — prevents unlimited subdivision


Test Cases:

The approach was tested on several geometries, including:

Circle
Rectangle
Triangle
Ellipse
Aerofoil
Complex geometry

Point distributions were compared at tolerances ranging from 1 down to
0.001. Lower tolerance values produced finer refinement near boundaries and
captured more geometric detail, while higher tolerance values produced a
sparser and more computationally efficient point distribution.


Tools and Technologies:

Python
NumPy
SciPy
Matplotlib
Shapely


Key Learning Outcomes:

Mesh-free CFD concepts
Cartesian point-cloud generation
Quadtree-based adaptive refinement
Signed Distance Functions for boundary representation
Computational geometry
Scientific programming and visualisation in Python
Trade-offs between geometric accuracy and computational cost


Future Work:

Extend the method from two dimensions to three dimensions
Improve refinement criteria for different flow conditions
Make Signed Distance Function calculations faster for complex geometries
Connect the point-cloud generation with a full mesh-free CFD solver
Explore hybrid methods combining mesh-free and particle-based approaches


Author:

Akhil Anem
Aeronautical Engineer
Hyderabad, India


Acknowledgements:

Dr Tao Zhang, project supervisor, for guidance,
support provided during the MSc individual project.

   

