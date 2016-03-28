If you want to save a trajectory to file, it's very simple. 

There are two kinds of files supported, binary files and CSV (comma-separated values) files. Binary Files are more space efficient, and usually carry the `.traj` file extension, while CSV files are human readable and can be imported into programs such as Microsoft Excel and Tableau for viewing.

Both the Java and C variants of the library have support for file exporting and importing.

# C
## Saving
Binary File:
```c
FILE *fp = fopen("myfile.traj", "wb");
pathfinder_serialize(fp, trajectory, trajectory_length);
fclose(fp);
```

CSV File:
```c
FILE *fp = fopen("myfile.csv", "w");
pathfinder_serialize_csv(fp, trajectory, trajectory_length);
fclose(fp);
```

## Loading
Binary File: 
```c
FILE *fp = fopen("myfile.traj", "rb");
Segment trajectory[1024];     // Over allocate as we don't know the length yet
int length = pathfinder_deserialize(fp, trajectory);
fclose(fp);
```

CSV File:
```c
FILE *fp = fopen("myfile.csv", "r");
Segment trajectory[1024];     // Over allocate as we don't know the length yet
int length = pathfinder_deserialize_csv(fp, trajectory);
fclose(fp);
```

# Java
## Saving
Binary File:
```java
File myFile = new File("myfile.traj");
Pathfinder.writeToFile(myFile, trajectory);
```

CSV File:
```java
File myFile = new File("myfile.csv");
Pathfinder.writeToCSV(myFile, trajectory);
```

## Loading
Binary File:
```java
File myFile = new File("myfile.traj");
Trajectory trajectory = Pathfinder.readFromFile(myFile);
```

CSV File:
```java
File myFile = new File("myfile.csv");
Trajectory trajectory = Pathfinder.readFromCSV(myFile);
```