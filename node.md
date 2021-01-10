# (class)Node

Responsible for the vertices of a graph

**`---------------> Terminology of class`**
***

- int id =  Identify the vertex we want to get.
- int tag = Saves the length of the route from the starting point to the same vertex.
- string info = 

-double weight = save the weight of the vertex.

-geo_location pos =save the position of the vertex

**`#---------------------->**Realizations**<--------------------------#`**

### def __init__(self, id, tag=0, weight=0.0, info=None, pos=None).   
ֿInitializes the values of the class

------------------
### def __str__(self):  
This method returns the string representation of the object

------------------ 
### def __repr__(self):  
function returns the object representation in string format. 

------------------   
### def __lt__(self, other):
Returns the greater weight  


### - [For to implementaion node](https://github.com/hay2202/OOP-Ex3/blob/master/src/node.py)
