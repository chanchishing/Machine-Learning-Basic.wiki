### 4. UMAP (Uniform Manifold Approximation and Projection)
**"Balancing Local and Global Structure"**

UMAP is a relatively new technique (published in 2018) that is often viewed as a superior alternative to t-SNE. While t-SNE is fantastic for separating clusters, it is computationally slow and often destroys the **global** relationship between those clusters (e.g., Cluster A might end up far from Cluster B even if they are somewhat related).

*   **The Goal:** UMAP aims to preserve the **local neighborhoods** (like t-SNE) while also preserving the **global structure** (like PCA/Isomap).
*   **The Mechanism:**
    *   It constructs a high-dimensional graph representing the "fuzzy" topological structure of the data.
    *   It then optimizes a low-dimensional graph to be as structurally similar as possible to the high-dimensional one.
*   **Why use it over t-SNE?**
    1.  **Speed:** UMAP is significantly faster and scales well to very large datasets (millions of samples).
    2.  **Global Structure:** In a t-SNE plot, the distance between two distinct clusters is often meaningless. In UMAP, the distance between clusters implies similarity (e.g., similar cell types in biology will group closer together).

---

### Summary of Differences

| Method | Core Idea | Focus | Best Used For |
| :--- | :--- | :--- | :--- |
| **MDS** | Preserve pairwise distances | **Global** Geometry | When you only have a distance matrix (not features). |
| **Isomap** | Preserve Geodesic distances | **Global** Geometry (Curved) | "Unrolling" continuous curved data (manifolds). |
| **t-SNE** | Keep neighbors close | **Local** Neighborhoods | **Visualization** of distinct clusters (small/medium data). |
| **UMAP** | Balance topology | **Local & Global** Structure | **General purpose** non-linear reduction & large datasets. |