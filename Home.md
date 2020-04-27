# ICP 12 (Graph Frames & GraphX)
## Introduction
Graph processing is an important aspect of analysis that applies to a lot of use cases. In this ICP, I worked on GraphFrames. I created Graph Frames with vertices and edges. We also performed various actions on the graphs and eventually saved it to a file.

### Input
1. Importing the datasets(station_data, trips_data) and creating DataFrames directly. 
 ![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/1.PNG)
1. Concatenating two columns into one separated by comma. Here I am concatenating lat and long columns.
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/2.PNG)
1. Dropping all the duplicates in the dataset
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/3.PNG)
1. #4 & #5 
### Output
* Displays output of two DataFrames that's been created in the 1st step.
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/1_out.PNG)
* Output of step 2 (concatenating two cols)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/2_out.PNG)
* Output of step 3 (Result after dropping all the duplicates)
![](https://github.com/paul-gmz/BDP-ICP12/blob/master/Documentation/3_out.PNG)
## Issues/Limitation
I haven't encountered any issues in this ICP. It wasn't very complicated and went pretty smooth.  
## References
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/graph-analysis-tutorial.html

