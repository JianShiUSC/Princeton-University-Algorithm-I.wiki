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
