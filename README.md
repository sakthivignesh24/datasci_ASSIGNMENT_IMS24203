# DSC212: Modularity on the Karate Club Graph

DONE BY SAKTHIVIGNESH 
                        ROLL NUMBER : IMS24203

This repository contains my solution for the DSC212: Graph Theory research assignment. In this project, I implemented a community detection algorithm, **recursive spectral modularity partitioning**, to analyze the social structure of the **Karate Club graph**.

## Project Overview & How I Did It

In this project, I implemented a community detection algorithm, recursive spectral modularity partitioning, to analyze the social structure of the Karate Club graph.

Here's a breakdown of what I did from start to finish:

1.  **Set Up:** I imported `networkx` for graph analysis, `numpy` for linear algebra (eigenvectors), and `matplotlib` for plotting.
2.  **Load Data:** I loaded the built-in `nx.karate_club_graph()`.
3.  **Implement the Core Algorithm:**
    * I wrote a helper function (`calculate_B_restricted`) to compute the **modularity matrix (B)** for any given subset of nodes.
    * I built the main recursive loop that starts with all 34 nodes as one community. In each step, it:
        * Calculates the **leading eigenvalue (λ₁) and eigenvector (u₁)** of that community's modularity matrix.
        * Uses a **stopping condition**: If λ₁ ≤ 0, I stopped splitting that group.
        * **Performs the split**: If λ₁ > 0, I split the community into two new groups based on the positive or negative signs of the elements in the eigenvector.
        * This process was repeated for the new, smaller communities until no more splits could be made.
4.  **Track and Visualize Splits:**
    * At each iteration, I stored the state of the community partitions.
    * After the algorithm finished, I looped through this history and plotted a separate graph for each step, showing how the communities were divided, using different colors for each group.
5.  **Analyze Node Metrics:**
    * At each iteration, I also computed four node metrics for the *entire* graph: **degree, betweenness, closeness, and clustering**.
    * I plotted the "evolution" of these metrics using **heatmaps**, which clearly showed the metric value for all 34 nodes across every step of the algorithm.
6.  **Discuss Results:**
    * Finally, I wrote a discussion that identified the key central nodes (0 and 33, the instructor and administrator) and explained how their high centrality scores were a direct result of their "bridge" positions between the two main factions that my algorithm successfully identified.

## Tasks Completed

The included Jupyter Notebook (`.ipynb`) runs from top-to-bottom and successfully completes all 5 assignment tasks:

-   ✅ **Implementation** of recursive spectral modularity partitioning.
-   ✅ **Visualization** of the graph splits at each iteration.
-   ✅ **Computation** of all four required node metrics.
-   ✅ **Plotting** of the metric evolution for every node.
-   ✅ **Discussion** and analysis of the results.

## Libraries Used

This project relies on Python 3 and the following main libraries:

* **NetworkX**: For creating, manipulating, and analyzing the graph.
* **NumPy**: For numerical operations, especially handling matrices and eigenvectors.
* **Matplotlib**: For all visualizations, including the graph splits and the heatmaps.
* **Jupyter**: (or Jupyter Lab/VS Code Notebooks) To run the `.ipynb` file.

All dependencies are listed in the `requirements.txt` file.

## How to Run

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd <your-repository-name>
    ```
2.  **(Recommended) Create and activate a virtual environment:**
    ```bash
    # macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    
    # Windows
    python -m venv venv
    .\venv\Scripts\activate
    ```
3.  **Install the required packages:**
    ```bash
    pip install -r requirements.txt
    ```
4.  **Start the Jupyter server:**
    ```bash
    jupyter notebook
    ```
    This will open a new tab in your browser.
5.  **Open the notebook** (`DSC212_Assignment.ipynb`) and click "Run all" to execute the cells from top to bottom and see all my outputs.
