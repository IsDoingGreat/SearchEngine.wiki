## Simple PageRank with java
> Note. this code very simple and doesn't have good performance
> To test:

> javac PageRank.java

> java PageRank


> Enter the Number of WebPages:
```
5
````
> Enter the adjacency matrix with 1->PATH & 0->NO_PATH between two pages: 
```
0 1 0 0 0
0 0 0 0 1
1 1 0 1 1
0 0 1 0 1 
0 0 0 1 0
```

```java
import java.util.Scanner;

public class PageRank {

    public int path[][];
    public double pageRank[];
    public int totalNodes;

    public PageRank(int totalNodes) {
        this.totalNodes = totalNodes;
        this.path = new int[totalNodes][totalNodes];
        this.pageRank = new double[totalNodes];
    }

    public void calc() {
        int ITERATION_STEP = 0;
        double dampingFactor = 0.85;
        double currentPageRank[] = new double[totalNodes];
        double initialPageRank;
        initialPageRank = 1 / (double) totalNodes;


        // Initial value of PageRank
        for (int k = 0; k < totalNodes; k++) {
            this.pageRank[k] = initialPageRank;
        }
        printCurrentStateOfPageRank(pageRank, ITERATION_STEP);

        // Iterations
        while (ITERATION_STEP < 2) {
            // Store the PageRank for all nodes in temporary array (currentPageRank)
            for (int k = 0; k < totalNodes; k++) {
                currentPageRank[k] = this.pageRank[k];
                this.pageRank[k] = 0;
            }

            for (int internalNodeNumber = 0; internalNodeNumber < totalNodes; internalNodeNumber++) {
                for (int externalNodeNumber = 0; externalNodeNumber < totalNodes; externalNodeNumber++) {
                    if (this.path[externalNodeNumber][internalNodeNumber] == 1) {
                        int k = 0;
                        int outGoingLinks = 0;  // Count the Number of Outgoing Links for each externalNodeNumber

                        while (k < totalNodes) {
                            if (this.path[externalNodeNumber][k] == 1) {
                                outGoingLinks = outGoingLinks + 1; // Counter for Outgoing Links
                            }

                            k = k + 1;
                        }

                        // Calculate PageRank
                        this.pageRank[internalNodeNumber] += currentPageRank[externalNodeNumber] * (1 / (double)outGoingLinks);
                    }
                }
            }

            ITERATION_STEP = ITERATION_STEP + 1;
            printCurrentStateOfPageRank(pageRank, ITERATION_STEP);
        }

        // Add the damping factor to PageRank
        for (int k = 0; k < totalNodes; k++) {
            this.pageRank[k] = (1 - dampingFactor) + dampingFactor * this.pageRank[k];
        }

        // Display final PageRank
        System.out.println("Final step after adding damping factor");
        printCurrentStateOfPageRank(pageRank, ITERATION_STEP);

    }

    private void printCurrentStateOfPageRank(double[] pageRank, int ITERATION_STEP) {
        System.out.println("Initial PageRank Values, " + ITERATION_STEP + "th Step:");
        for (int i = 0; i < pageRank.length; i++) {
            System.out.printf("Page Rank of " + i + " is :\t" + this.pageRank[i] + "\n");
        }
        System.out.println();
    }

    public static void main(String args[]) {
        Scanner scanner = new Scanner(System.in);
        System.out.println("Enter the number of pages:");
        int totalNodes = scanner.nextInt();
        System.out.println("Enter the adjacency matrix with 1->PATH & 0->NO_PATH between two pages:");

        PageRank pageRank = new PageRank(totalNodes);
        for (int i = 0; i < totalNodes; i++) {
            for (int j = 0; j < totalNodes; j++) {
                pageRank.path[i][j] = scanner.nextInt();
                if (j == i) {
                    pageRank.path[i][j] = 0;
                }
            }
        }
        pageRank.calc();
    }
}
```