### Activity Diagram - Lecturer
This activity diagram depicts how a lecturer is able to login to Moodle, choose a particular graph question, write an acceptance criteria for that question and verify that submission. 
![](https://github.com/dinoanasta/SoftwareDesignProject/blob/master/thosearethegraphs/activity%20diagram%20-%20lecturer.jpg)

### Activity Diagram - Student
This activity diagram depicts how a student is able to login to Moodle, choose a particular graph question and submit their answer (submission graph) for that question.
![](https://github.com/dinoanasta/SoftwareDesignProject/blob/master/thosearethegraphs/activity%20diagram%20-%20student.jpg)

### Class Diagram - Graph Marker
This class diagram describes the structure of the graph marking software by highlighting all the classes, attributes and relationships within the software.

![](https://github.com/dinoanasta/SoftwareDesignProject/blob/master/thosearethegraphs/class%20diagram%20-%20graph%20marker.jpg)

### Component Diagram - Graph Marker
This component diagram describes the organization and interaction of the physical components of the graph marking software. The web browser interacts with the Moodle plugin through an interface. Both the Moodle marker and plugin components receive data from the database component.
![](https://github.com/dinoanasta/SoftwareDesignProject/blob/master/thosearethegraphs/component%20diagram%20-%20graph%20marker.jpg)

### Deployment Diagram - Graph Marker
The deployment diagram details the 3 devices used in the graph marking software: web browser, web server, and a marker server.
![](https://github.com/dinoanasta/SoftwareDesignProject/blob/master/thosearethegraphs/deployment%20diagram%20-%20graph%20marker.jpg)

### Sequence Diagram - Lecturer
This sequence diagram illustrates, sequentially, the interaction between the lecturer, graph marker plug-in and the Moodle/database server. 
![](https://github.com/dinoanasta/SoftwareDesignProject/blob/master/thosearethegraphs/sequence%20diagram%20-%20lecturer.jpg)

### Sequence Diagram - Student
This sequence diagram illustrates, sequentially, the interaction between the student, graph marker plug-in and the Moodle/database server. 
![](https://github.com/dinoanasta/SoftwareDesignProject/blob/master/thosearethegraphs/sequence%20diagram%20-%20student.jpg)

### State Diagram - Graph Marker 
This state diagram describes different states a submission is in while its in a buffer/queue of other submissions, that is 
a submission can be in one of the three following states: 'unmarked', 'pass' or 'failure'.
![](https://github.com/dinoanasta/SoftwareDesignProject/blob/master/thosearethegraphs/state%20diagram%20-%20graph%20marker.jpg)

### Use Case Diagram - Graph Marker
This use case diagram illustrates the many different ways lecturers and students can use the graph marking software.
![](https://github.com/dinoanasta/SoftwareDesignProject/blob/master/thosearethegraphs/use%20case%20diagram%20-%20graph%20marker.jpg)