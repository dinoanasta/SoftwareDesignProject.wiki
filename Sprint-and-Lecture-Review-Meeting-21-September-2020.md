## Lecture Review  16/09/2020
Pravesh would like us to add a 'Delete all edges' and an 'add all edges' button to the interface. He would also like us to do the following:

Ensure that the 'Load graph' should be done in a single click. In addition, we should remove the 'draw edges' button.

Add a 'Set root' button on lecturer’s side, and remove this option for the student.

Change Lecturer interface title text to 'Graph Setup'.

Have incorrect check link to article/video on the algorithm.

Fix bug for some incorrect graphs being marked correct – whole graph is mostly correct until some leaf node. Possibly related to submissions where not all of the vertices are in the answer graph.

Fix edge drawing bug on student side.

Add image of question graph below student canvas.

Allow students to add vertices, for free-form/open-ended questions, lecturer just chooses whether the graph is weighted and/or directed.

Finally, Pravesh insisted that the group focus its efforts this sprint on creating a 'free-form' interface. 

## Sprint Review and Planning  21/09/2020

It was decided that we would create separate branches for every new feature for the project and make use of the pull request to ensure that changes don't ruin the software and add in bugs. For this to work the group needs to make sure to keep strong communication between each other to make sure that no one changes anything that messes up logic, functionality etc. 

Pravesh wants us to work on the 'free-form' graph as our main priority, but that will be a bit difficult for now. So, we need to do other smaller tasks first, then work on the free-form when we're done.

We decided to add in dragging functionality for the student side (only for the free form question). To do this we should add in different conditionals for the 'userType' variable.

It was eventually decided that to make a free-form graph, we would need to make another .HTML file that is basically the lecturer .HTML file excluding the 'Question Type' section of that code. We just need to ask Pravesh to give students access to the free form graph .HTML file.
Things to do for this sprint:

1.	Delete/Draw all edges button for the student side 
2.	Free-form graph (Put majority of the points on this story).
3.	Ensure we fix issues with the 'load graph' button, so that nothing bad happens if you press 'load graph' more than once. 
4.	Have just one big div in the student sides. (so it's just the canvas and editing tools).
5.	Remove the 'root section' of the student side, as students don't need access to the roots.
6.	Tell Pravesh to do the link for the algorithm.
