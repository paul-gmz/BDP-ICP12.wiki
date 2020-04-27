# ICP 12 (Graph Frames & GraphX)
## Introduction
Graph processing is an important aspect of analysis that applies to a lot of use cases. In this ICP, I worked on GraphFrames. I created Graph Frames with vertices and edges. I also performed various actions on the graph like motif finding that refers to searching for structural patterns in a graph and eventually saved it to a file.

### Input
1. Importing the datasets(station_data, trips_data) and creating DataFrames directly. 
 ![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/1.PNG)
1. Concatenating two columns into one separated by comma. Here I am concatenating lat and long columns.
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/2.PNG)
1. Dropping all the duplicates in the dataset
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/3.PNG)
1. #4 & #5 Changing the name of the cols (lat to latitude, and long to longitude)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/4.PNG)
1. Creating new DataFrame `station_vertices` that only have 1 cols id, and crating another dataFrame `trip_edges` that has 2 cols (Start Station as src and End Station as dst) and creating a GraphFrame with this two dfs
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/6.PNG)
1. Shows vertices of the graphFrame created in the previous stage
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/7.PNG)
1. Shows edges of the graphFrame
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/8.PNG)
1. Shows vertex in-degree of the graphFrame
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/9.PNG)
1. Shows vertex out-degree of the graphFrame
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/10.PNG)
1. Motif findings. Below code searches vertices connected by edges.
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/11.PNG)

Bonus
1. Displays vertex degree
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/b1.PNG)
1. Most common destinations in the dataset from location to location. It is basically grouping by src and dst and counting the number of trips from same station A to B and displaying the top 10.
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/b2.PNG) 
1. Display stations with the highest ratio of in degrees but fewest out degrees. Joining inDeg and outDeg DFs on id and creating a new col of the ratio of inDeg & OutDeg and displaying the top 10
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/b3.PNG)
1. Saving graphs to a file
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/b4.PNG)

### Output
* Displays output of two DataFrames that's been created in the 1st step.
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/1_out.PNG)
* Output of step 2 (concatenating two cols)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/2_out.PNG)
* Output of step 3 (Result after dropping all the duplicates)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/3_out.PNG)
* Output of step 4 (result after changing the cols name)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/4_out.PNG)
* Output of step 6 (display all the vertices of the graphframe)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/7_out.PNG)
* Output of step 7 (display all the edges of the graphframe)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/8_out.PNG)
* Output of step 8 (display all the vertex in-degree of the graphframe)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/9_out.PNG)
* Output of step 9 (display all the vertex out-degree of the graphframe)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/10_out.PNG)
* Output of step 10.
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/11_out.PNG)


Bonus
* Displays vertex degree of the graphFrame
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/b1_out.PNG)
* Most common destination from location to location
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/b2_out.PNG)
* Display stations with the highest ratio of in degrees but fewest out degrees.
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/b3_out.PNG)
* Saved to a file
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/b4_out.PNG)

## Issues/Limitation
I haven't encountered any issues in this ICP. It wasn't very complicated and went pretty smooth.  
## References
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/graph-analysis-tutorial.html

