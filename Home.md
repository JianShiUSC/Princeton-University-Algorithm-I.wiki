Welcome to the Princeton-University-Algorithm-I wiki!
##UNION-FIND
#### Dynamic connectivity   
Dynamic connectivity: Given a set of N objects
* Union command: connect two objects
* Find/Connected query: is there a path connecting the two objects?

Connected components: Maximal set of objects that are mutually connected.

Implementing the operations:
* Find query: Check if two objects are in the same component. 
* Union command: Replace components containing two objects with their union.

Union-find data type (API)   
![](https://github.com/JianShiUSC/Princeton-University-Algorithm-I/blob/master/book%20material/union-find.png)

#### Quick find
Quick-find
* Data structure
   * Integer array id[] of length N.
   * Interpretation: p and q are connected iff they have the same id.
* Find: Check if p and q have the same id.
* Union: To merge components containing p and q, change all entries whose id equals id[p] to id[q].   

[Quick-find: Java implementation](https://github.com/JianShiUSC/Princeton-University-Algorithm-I/blob/master/week1%20UNION-FIND/QuickFindUF.java)   
Quick-find is too slow: Union is too expensive. It takes N^2 array accesses to process a sequence of N union commands on N objects.

#### Quick union