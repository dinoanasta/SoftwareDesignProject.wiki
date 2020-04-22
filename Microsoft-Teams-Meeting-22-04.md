Notes
* Ask if student is submitting code or just building a graph visually
* Graph - access to adjacent nodes, weights, colour
* Lecturer inputs answer as an adjacency matrix: [[row1], [row2], ... , [rowN]]

Graph Class
* Adjacency Matrix 
* Total weight
* Array of vertices
* Array of edges
* Source node
* Number of Vertices

Vertex Class
* Constructor( vertexVal ) - vertexVal, vertexID, xVal, yVal
* Adjacency list (neighbors)
* Degree (number of neighbors)
* Color
* function DrawVertex()
* function updateCoOrds() - sets new xVal and yVal based on mouse handler

Edge Class
* Constructor( Vertex 1, Vertex 2 ) -  vertexValue, vertexID, xVal , yVal 
* function DrawEdge()
* function updateCoOrds() - sets new line points based on mouse handler