# **PyChrono unofficial migration guide from v8.0 to v9.0.1**

This unofficial guide aims to provide support in upgrading PyChrono version from v8.0 to v9.0.1. Several functions changed their name, and some changed their arguments too. PyChrono 9 introduces a new collision system, therefore small variations in the simulation are expected.

Official documentation for PyChrono v8.0 can be found [here](https://api.projectchrono.org/8.0.0/).

Official documentation for PyChrono v9.0.1 can be found [here](https://api.projectchrono.org/).


 > [!WARNING]
> This guide is provided only as a support to upgrade the UAV_Sim_PyChrono simulator developed by ACSLab, since only the functions or classes used inside it are discussed.

> [!IMPORTANT] 
> This document is organized into paragraphs, each one dedicated to a specific Class or Namespace. Links to the official Chrono website are added to quickly check the functions/classes discussed in that paragraph. Tables report how to substitute functions or classes when upgrading from PyChrono 8.0 to PyChrono 9.0.1. Snippets of the UAV_Sim_PyChrono simulator code are added to help identify where each function/class is called. 


## 1. **PyChrono Templated Classes**
> [!NOTE]
In C++ Chrono has several templated classes, that are not natively supported by Python. Only the \<double> version are integrated in PyChrono. 
Templated PyChrono class names are different with respect to the Chrono counterpart, as either a 'D' (PyChrono 8.0) or  a 'd' (PyChrono 9.0.1) is appended to emphasize the \<double> precision usage. All other PyChrono classes and functions have the same name as their Chrono counterpart.

Documentation for these templated classes can be found here: [v8.0](https://api.projectchrono.org/8.0.0/pychrono_reference.html), [v9.0.1](https://api.projectchrono.org/pychrono_reference.html)

Below is a Python snippet illustrating how the templated classes appear in the UAV_Sim_PyChrono source code:

```python
chrono.<templated_class_name>
```

* The following templated classes changed name:  

    | PyChrono 8.0              | PyChrono 9.0.1            |
    |:--------------------------|:--------------------------|
    | ChVectorD()               | ChVector3d()              |
    | ChQuaternionD()           | ChQuaterniond()           |
    | ChCoordsysD()             | ChCoordsysd()             |
    | ChMatrix33D()             | ChMatrix33d()             |
    | ChFrameD()                | ChFramed()                |

## 2. **Chrono Namespace**

Documentation for the chrono namespace can be found here: [v8.0](https://api.projectchrono.org/8.0.0/namespacechrono.html), [v9.0.1](https://api.projectchrono.org/namespacechrono.html)

Below is a Python snippet illustrating how the classes in this namespace appear in the UAV_Sim_PyChrono source code:
    
```python
chrono.<class_name>
```  

* The following classes changed name:

    | PyChrono 8.0              | PyChrono 9.0.1              |
    |:--------------------------|:----------------------------|
    | ChFunction_Const()        | ChFunctionConst()           |
    | ChMaterialSurfaceNSC()    | ChContactMaterialNSC()      |
    | ChLineShape()             | ChVisualShapeLine()         |
    | ChTriangleMeshShape()     | ChVisualShapeTriangleMesh() |
    | ChObjFileShape()          | ChVisualShapeModelFile()    |

* The following class has been removed from PyChrono 9.0.1 and substituted.

    | PyChrono 8.0              | PyChrono 9.0.1              |
    |:--------------------------|:----------------------------|
    | ChLinkMateXdistance()     | ChLinkMateDistanceZ()       |

    >[!WARNING]
    As it is clear from the naming, the two classes are not equivalent. This class is used only in the x8copter.py file.
    To ensure full compatibility using the new class, the drone CAD module should be exported again using the PyChrono 9.0.1 SolidWorks plugin as suggested in [Section 9](#9-solidworks-cad-import). This function change is reported here only for completeness.


## 3. **chrono::ChBody Class Reference**

Documentation for this class reference can be found here: [v8.0](https://api.projectchrono.org/8.0.0/classchrono_1_1_ch_body.html), [v9.0.1](https://api.projectchrono.org/classchrono_1_1_ch_body.html)

Below is a Python snippet illustrating how the functions in this class appear in the UAV_Sim_PyChrono source code:

```python
self.m_box: chrono.ChBody = chrono.ChBody()
self.m_box.<ChBody_function>

self.m_frame: chrono.ChBody = chrono.ChBody()
self.m_frame.<ChBody_function>

self.m_ball1 = chrono.ChBodyEasySphere(...)
self.m_ball1.<ChBody_function>
self.m_ball2 = chrono.ChBodyEasySphere(...)
self.m_ball2.<ChBody_function>

ball.<ChBody_function>
body_1.<ChBody_function>
```

* The following functions changed name:
  
    | PyChrono 8.0              | PyChrono 9.0.1        |
    |:--------------------------|:----------------------|
    | GetFrame_REF_to_abs()     | GetFrameRefToAbs()    |
    | GetFrame_COG_to_abs()     | GetFrameCOMToAbs()    |
    | Accumulate_force()        | AccumulateForce()     |
    | Accumulate_torque()       | AccumulateTorque()    |


* The following function was removed and can be substituted with the following two:

    | PyChrono 8.0                 | PyChrono 9.0.1                            |
    |:-----------------------------|:------------------------------------------|
    | Empty_forces_accumulators () | AddAccumulator() <br> EmptyAccumulator(0) |



## 4. **chrono::ChFrameMoving Class Reference**

Documentation for this class reference can be found here: [v8.0](https://api.projectchrono.org/8.0.0/classchrono_1_1_ch_frame_moving.html), [v9.0.1](https://api.projectchrono.org/classchrono_1_1_ch_frame_moving.html)

Below is a Python snippet illustrating how the functions in this class appear in the UAV_Sim_PyChrono source code:

```python
self.m_box: chrono.ChBody = chrono.ChBody()
self.m_box.GetFrame_COG_to_abs().<ChFrameMoving_function>

my_box.GetFrame_REF_to_abs().<ChFrameMoving_function>

self.m_frame_csys.<ChFrameMoving_function>
self.m_box_csys.<ChFrameMoving_function>
self.m_box_csys.<ChFrameMoving_function>
self.m_box_csys.<ChFrameMoving_function>
```
> [!IMPORTANT] 
> Here are reported the old PyChrono 8.0 *GetFrame* functions, that are not anymore supported in PyChrono 9.0.1. To update them look at [Section 3](#3-chronochbody-class-reference)

* The following Functions changed name:
  
    | PyChrono 8.0              | PyChrono 9.0.1                |
    |:--------------------------|:------------------------------|
    | GetCoord()                | GetCoordsys()                 |
    | TransformParentToLocal()  | TransformPointParentToLocal() |

## 5. **chrono::ChSystemNSC Class Reference**

Documentation for this class reference can be found here: [v8.0](https://api.projectchrono.org/8.0.0/classchrono_1_1_ch_system_n_s_c.html), [v9.0.1](https://api.projectchrono.org/classchrono_1_1_ch_system_n_s_c.html)

Below is a Python snippet illustrating how the functions in this class appear in the UAV_Sim_PyChrono source code:

```python
self.m_sys = chrono.ChSystemNSC()
self.m_sys.<ChSystemNSC_function>
```

* In PyChrono 9.0.1 the default Collision system type is NOT automatically set.
It is necessary to explicitly call SetCollisionSystemType() function before setting the system solver with chrono.ChSolverPSOR() in the simulation.py file.

    ```python
    # ADD the following line
    self.m_sys.SetCollisionSystemType(chrono.ChCollisionSystem.Type_BULLET)

    # Already present in the code
    self.m_solver = chrono.ChSolverPSOR()
    self.m_sys.SetSolver(self.m_solver) 
    ```

    | PyChrono 8.0              | PyChrono 9.0.1                                               |
    |:--------------------------|:-------------------------------------------------------------|
    | N/A                       | SetCollisionSystemType(chrono.ChCollisionSystem.Type_BULLET) |


* The following function changed name:

    | PyChrono 8.0              | PyChrono 9.0.1                    |
    |:--------------------------|:----------------------------------|
    | Set_G_acc()               | SetGravitationalAcceleration()    |


## 6. **chrono::ChMarker Class Reference**

Documentation for this class reference can be found here: [v8.0](https://api.projectchrono.org/8.0.0/classchrono_1_1_ch_marker.html), [v9.0.1](https://api.projectchrono.org/classchrono_1_1_ch_marker.html)

Below is a Python snippet illustrating how the functions in this class appear in the UAV_Sim_PyChrono source code:

```python
self.marker_pixhawk = chrono.ChMarker()
self.marker_pixhawk.<ChMarker_function>
self.sim.marker_pixhawk.<ChMarker_function>

self.marker_pixhawk_2 = chrono.ChMarker()
self.marker_pixhawk_2.<ChMarker_function>

marker_0_1 = chrono.ChMarker()
marker_0_1.<ChMarker_function>
```

* The following Functions changed name:

    | PyChrono 8.0           | PyChrono 9.0.1          |
    |:-----------------------|:------------------------|
    | GetAbsCoord()          | GetAbsCoordsys()        |
    | GetAbsCoord_dt()       | GetAbsCoordsysDt()      |
    | GetAbsCoord_dtdt()     | GetAbsCoordsysDt2()     |
    | GetAbsWvel()           | GetAbsAngVel()          |
    | GetAbsWacc()           | GetAbsAngAcc()          |

* The following function changed name and arguments. PyChrono 8.0 requires a ChCoordsysD() object as argument, whereas PyChrono 9.0.1 requires a ChFramed() object. Therefore the argument must be tranformed in the following way:

    | PyChrono 8.0                             | PyChrono 9.0.1                                                  |
    |:-----------------------------------------|:----------------------------------------------------------------|
    | Impose_Abs_Coord(chrono.ChCoordsysD())   | ImposeAbsoluteTransform(chrono.ChFramed(chrono.ChCoordsysd()))  |


## 7. **chrono::ChBodyAuxRef Class Reference**

Documentation for this class reference can be found here: [v8.0](https://api.projectchrono.org/8.0.0/classchrono_1_1_ch_body_aux_ref.html), [v9.0.1](https://api.projectchrono.org/classchrono_1_1_ch_body_aux_ref.html)

Below is a Python snippet illustrating how the functions in this class appear in the UAV_Sim_PyChrono source code:

```python
body_0 = chrono.ChBodyAuxRef()
body_0.<ChBodyAuxRef_function>

body_1 = chrono.ChBodyAuxRef()
body_1.<ChBodyAuxRef_function>
```
* The following Functions changed name:

    | PyChrono 8.0           | PyChrono 9.0.1          |
    |:-----------------------|:------------------------|
    | SetBodyFixed()         | SetFixed()              |
    | SetFrame_COG_to_REF()  | SetFrameCOMToRef()      |
    | SetCollide()           | EnableCollision()       |



## 8. **chrono::ChCollisionModel Class Reference**

Documentation for this class reference can be found here: [v8.0](https://api.projectchrono.org/8.0.0/classchrono_1_1collision_1_1_ch_collision_model.html), [v9.0.1](https://api.projectchrono.org/classchrono_1_1_ch_collision_model.html)

Below is a Python snippet illustrating how the functions in this class appear in the UAV_Sim_PyChrono source code:

```python
body_1 = chrono.ChBodyAuxRef()
body_1.<ChBodyAuxRef_function>
body_1.GetCollisionModel().<ChCollisionModel_function>
```

* The following functions changed name and behavior.
PyChrono 8.0 required to add collision shapes between the explicit function calls of ClearModel() and BuildModel(). PyChrono 9.0.1 requires only to explicitly add the collision model with the AddCollisionModel() function. PyChrono 9.0.1 features a Clear() function, but it is not required to be called. PyChrono 9.0.1 does not feature a function to build the collision model. It is automatically done. The workflow is shown here.


    | PyChrono 8.0           | PyChrono 9.0.1          |
    |:-----------------------|:------------------------|
    | body_1.GetCollisionModel().ClearModel() <br>   *---add collision shapes---* <br>  body_1.GetCollisionModel().BuildModel()        | body_1.AddCollisionModel(chrono.ChCollisionModel()) <br>   *---add collision shapes---* |

* Triangle shaped collision object are added to the collision model in a different way. In PyChrono 8.0, it was possible to add a triangle mesh to the collision system using AddTriangleMesh() function.
In PyChrono 9.0.1 it is needed to create a ChCollisionShapeTriangleMesh() object first, that later can be added to the collision system with the AddShape() function.
Documentation for ChCollisionShapeTriangleMesh can be found here: [v9.0.1](https://api.projectchrono.org/classchrono_1_1_ch_collision_shape_triangle_mesh.html)


    | PyChrono 8.0           | PyChrono 9.0.1          |
    |:-----------------------|:------------------------|
    | **AddTriangleMesh**(material, trimesh, is_static, is_convex, pos, rot, sphereswept_radius)      | *mesh_shape* = chrono.ChCollisionShapeTriangleMesh(material,trimesh, is_static, is_convex, sphereswept_radius) <br> *frame* = chrono.ChFramed(pos, rot) <br> **AddShape**(*mesh_shape*, *frame*)

* Boxed shaped collision objects are added to the collision model in a different way. In PyChrono 8.0 it was possible to add the box shaped collision object using the AddBox() function. In
PyChrono 9.0.1 it is needed to create a ChCollisionShapeBox() object first, that later can be added to the collision system with the AddShape() function. Moreover, the old AddBox() function required the box half-length variables (hx, hy, hz), whereas the new ChCollisionShapeBox() requires the full lengths (x, y, z).
Documentation for ChCollisionShapeBox can be found here: [v9.0.1](https://api.projectchrono.org/classchrono_1_1_ch_collision_shape_box.html)


    | PyChrono 8.0           | PyChrono 9.0.1          |
    |:-----------------------|:------------------------|
    | **AddBox** 	(material, hx, hy, hz, pos, rot) 	      | *collshape* = chrono.ChCollisionShapeBox (material, x, y, z) <br> *frame* = chrono.ChFramed(pos, rot) <br> **AddShape**(*collshape*, *frame*)


## 9. **SolidWorks CAD import**
   
To ensure full compatibility with the newest version of PyChrono, the UAV x8copter SolidWorks CAD model should be exported with the new SolidWorks plugin. Official installation guide and instructions are reported [here](https://api.projectchrono.org/chrono_solidworks_installation.html).

* Instead of importing to PyChrono the CAD model using its *modelname* (the full path without the file extension), PyChrono 9.0.1 requires to use the *absfilename* (the full path with the file extension). This variable is already defined in the UAV_Sim_PyChrono simulator.

    Change the following variable:

    ```python
    chrono.ImportSolidWorksSystem(<file_path>)
    ```

    | PyChrono 8.0              | PyChrono 9.0.1                    |
    |:--------------------------|:----------------------------------|
    | modulename                | absfilename                       |