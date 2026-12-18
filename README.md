# Graph
## STudent Information
Name:Tasmim Jannat
ID:26002159
Course:BSC in CSE
## Experiment Title
Graph
## Objective
•	To understand the Depth First Search (DFS) algorithm.
•	To perform DFS traversal on a directed graph.
•	To identify the parent and level of each vertex.
•	To calculate discovery and finishing times.
•	To find a path between a source and destination vertex.
•	To classify edges and determine whether the graph is a DAG.
•	To generate a topological ordering when possible.

## Problem Analysis
The problem is to implement Depth First Search (DFS) on a directed graph containing N vertices and M edges. The traversal starts from the given source vertex. After completing that traversal DFS visits any remaining unvisited vertices in ascending order.
During traversal the program records the parent, level, discovery time and finishing time of each vertex. It also finds a path from the source to the destination, counts the DFS trees, classifies the edges and checks whether the graph is a Directed Acyclic Graph (DAG).
If the graph is a DAG the program prints its topological order. Otherwise, it displays that topological ordering is not possible.
## Solution Approach
The problem is solved using an adjacency matrix and the DFS algorithm.
First the graph is stored in an adjacency matrix. DFS starts from the given source vertex and visits adjacent vertices in ascending order. Three colors are used to track the state of each vertex:
•	White (0): The vertex has not been visited.
•	Gray (1): The vertex is currently being visited.
•	Black (2): The vertex has been completely visited.
During DFS the program stores the required information for each vertex and classifies the edges. A separate DFS function is used to find the path between the source and destination. Finally back edges are used to detect cycles and determine whether topological sorting is possible.

## Algorithm
Step 1: Start the program.
Step 2: Read the number of vertices (N) and edges (M).
Step 3: Read all directed edges and store them in an adjacency matrix.
Step 4: Read the source and destination vertices.
Step 5: Initialize all vertices as unvisited.
Step 6: Start DFS from the source vertex.
Step 7: Visit adjacent vertices in ascending order.
Step 8: During DFS:
o	Mark the current vertex as gray.
o	Record its discovery time.
o	Store its parent and level.
o	Classify each edge.
o	Mark the vertex as black after visiting all adjacent vertices.
o	Record its finishing time.
Step 9: Run DFS on any remaining unvisited vertices.
Step 10: Print the DFS traversal and vertex information.
Step 11: Find and print the path from source to destination.
Step 12: Print the total number of DFS trees.
Step 13: Print the edge classifications.
Step 14: Check for back edges to determine whether the graph contains a cycle.
Step 15: If no cycle exists, print the topological order. Otherwise, print "Not Possible".
Step 16: Stop the program.

## Implementation
code
#include <stdio.h>
#define MAX 101

int n, graph[MAX][MAX];
int color[MAX];
int parent[MAX], level[MAX];
int discovery[MAX], finish[MAX];
int edgeType[MAX][MAX];
int timer = 0;
int order[MAX],count = 0;
int trees = 0;
int topo[MAX],topoCount = 0;
int cycle = 0;
int path[MAX],pathCount = 0;
int pathVisited[MAX];

void DFS(int u){
    color[u]=1;
    discovery[u]=++timer;
    order[count++]=u;

    for(int v=1; v<=n; v++){
        if(graph[u][v]){
            if (color[v]==0){
                edgeType[u][v]=1;
                parent[v]=u;
                level[v]=level[u]+1;
                DFS(v);
            }
            else if(color[v]==1){
                edgeType[u][v]=2;
                cycle=1;
            }
            else if(discovery[u]<discovery[v]){
                edgeType[u][v]=3;
            }
            else{
                edgeType[u][v]=4;
            }
        }
    }

    color[u]=2;
    finish[u]=++timer;
    topo[topoCount++]=u;
}
int findPath(int u, int dest){
    pathVisited[u]=1;
    path[pathCount++]=u;

    if(u==dest)
        return 1;

    for(int v=1; v<=n; v++){
        if(graph[u][v] && !pathVisited[v]){
            if(findPath(v, dest))
                return 1;
        }
    }
    pathCount--;
    return 0;
}
int main(){
    int m,u,v,source,dest;

    scanf("%d %d",&n,&m);

    for(int i=0; i<m; i++){
        scanf("%d %d", &u,&v);
        graph[u][v]=1;
    }

    scanf("%d %d",&source,&dest);

    for (int i=1;i<=n;i++) {
        parent[i]=-1;
        level[i]=0;
    }
    trees++;
    DFS(source);

    for(int i=1;i<=n;i++){
        if(color[i]==0){
            trees++;
            DFS(i);
        }
    }
    printf("DFS: ");
    for(int i=0;i<count;i++)
        printf("%d ",order[i]);

    printf("\n\n");
    printf("Vertex\tParent\tLevel\tDiscovery\tFinishing\n");

    for (int i=1;i<=n;i++) {
        printf("%d\t%d\t%d\t%d\t\t%d\n",i,parent[i],level[i],discovery[i],finish[i]);
    }

    printf("\nPath: ");

    if (findPath(source, dest)){
        for (int i=0; i < pathCount; i++)
            printf("%d ", path[i]);
    }
    else {
        printf("Not Found");
    }

    printf("\nDFS Trees: %d\n",trees);

    printf("\nEdge Classification:\n");

    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            if(graph[i][j]){
                printf("%d -> %d: ", i, j);

                if(edgeType[i][j]==1)
                    printf("Tree");
                else if(edgeType[i][j]==2)
                    printf("Back");
                else if(edgeType[i][j]==3)
                    printf("Forward");
                else
                    printf("Cross");

                printf("\n");
            }
        }
    }
    printf("\nDAG: ");

    if(cycle){
        printf("No\n");
        printf("Topological Order: Not Possible\n");
    }
    else{
        printf("Yes\n");
        printf("Topological Order: ");

        for (int i=topoCount-1;i>=0;i--)
            printf("%d ",topo[i]);
        printf("\n");
    }
    return 0;
}


## Result
Case#1Input:

5 6
1 2
1 3
1 4
2 4
3 4
5 3
1 4
Case#1Output:
DFS: 1 2 4 3 5
Vertex	Parent	Level	Discovery	Finishing
1	-1	0	1	8
2	1	1	2	5
3	1	1	6	7
4	2	2	3	4
5	-1	0	9	10
Path: 1 2 4
DFS Trees: 2
Edge Classification:
1 → 2: Tree
1 → 3: Tree
1 → 4: Forward
2 → 4: Tree
3 → 4: Cross
5 → 3: Cross
DAG: Yes
Topological Order: 5 1 3 2 4

Case#2Input:
4 4
1 2
2 3
3 1
4 2
1 4
Case#2Output:
DFS: 1 2 3 4
Vertex	Parent	Level	Discovery	Finishing
1	-1	0	1	6
2	1	1	2	5
3	2	2	3	4
4	-1	0	7	8
Path: Not Found
DFS Trees: 2
Edge Classification:
1 → 2: Tree
2 → 3: Tree
3 → 1: Back
4 → 2: Cross
DAG: No
Topological Order: Not Possible

The program successfully performs DFS traversal on a directed graph. It displays the traversal order, parent, level, discovery time and finishing time of each vertex. It also finds the path between the source and destination, counts the DFS trees, classifies all edges and checks whether the graph is a DAG. For graphs without cycles the program generates a topological ordering. For graphs containing cycles it displays that topological ordering is not possible.

## Complexity Analysis
The program uses an adjacency matrix to represent the graph. Creating the matrix, performing DFS traversal, finding a path and classifying edges require checking the vertices of the graph. As the number of vertices increases the execution time grows proportionally to the square of the number of vertices. The memory requirement also grows proportionally to the square of the number of vertices because the program stores the graph in an adjacency matrix.
## Discussion
In this problem, we implemented the DFS algorithm to explore a directed graph. The program helped us understand how DFS visits vertices and how discovery and finishing times are recorded.
We also learned how to identify different types of edges, including Tree, Back, Forward, and Cross edges. By checking for back edges, we can determine whether a directed graph contains a cycle.
One important part of this problem is topological sorting. It is possible only when the graph is a DAG. Through this implementation, we gained practical knowledge of graph traversal and its applications.
## Conclusion
In conclusion, we successfully implemented Depth First Search (DFS) for a directed graph using the C programming language. The program performs graph traversal, finds paths, classifies edges, and checks for cycles. It also generates a topological ordering when the graph is acyclic.
This problem improved our understanding of graph data structures and the practical use of DFS algorithms.
