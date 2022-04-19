Responsibility: Dylan Kemp

## Details

Since Body and ReferenceFrame are analogous , all the orient functions should be added to class body so that we can simply do:

`>>> A = Body('A')`  
`>>> B = Body('B')`  
`>>> A.orent_axis(B, axis , angle)`  

## Proposed Solutions

This issue is can be solved by adding the orient functions from ReferenceFrame to Body class that reference the frame
The five functions to be added are:

orient_axis  
orient_explicit  
orient_body_fixed  
orient_space_fixed  
orient_quaternion  

These functions are used to change the same type of orientation used by the frame

