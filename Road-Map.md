Road Map

### **3.0**
-Incorporate wrapped versions of AVL/Xfoil
 - create wrapper for AVL, pyAVL.
-Improve visualization 
 - add motor, landing gear, front view, and combine airfoil views
-make gradient friendly
 - use SNOPT
 - incorporate better fail flags
 


### **4.0**
- Initial Structural module
 - Euler-Bernoulli beam for composite beams With derivatives 
  -analyze wing spar and tail boom 
 - add wing deflection to visualization
  - line weight based on thickness of segment
 - Stress/deflection constants
- Add Dynamic stability constraints 



### **4.5**
- define wing bounds using splines and control points
 - approximate curve with linear segments and n segments?
- define load distribution of wing based on sectional lift  



### **5.0**
- Switch to CFD analysis
 - SU2 wrapped in python
 - find/make wrapped mesh warping module 



### **6.0**
- Switch to FEA analysis
