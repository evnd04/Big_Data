# Pokec Social Network Analysis with PySpark & GraphFrames (Google Colab)

This project analyzes the **Pokec** social network dataset using **PySpark** and **GraphFrames** in **Google Colab**. We load the Pokec relationships (edges) and user profiles (vertices) into Spark DataFrames, build a `GraphFrame`, and apply graph algorithms to study influence, community structure, reciprocity, shortest paths, and attribute-based patterns.

---

## Dataset

- **Pokec (SNAP)**: social network from the Slovak online social network Pokec  
  - Relationships (edges): directed links `src -> dst`
  - Profiles (vertices): user attributes (age, gender, region, etc.)
- Source: https://snap.stanford.edu/data/soc-Pokec.html

---

## Tech Stack

- Google Colab (Free)
- Python / PySpark
- GraphFrames (Spark graph library)

---

## Project Goals / Tasks

This notebook implements the following tasks:

1. **Setup** Spark + GraphFrames in Colab
2. **Load** Pokec relationships + profiles as Spark DataFrames
3. Build **GraphFrame(vertices, edges)**
4. Graph analysis:
   - **Top-20 Influencers** (in-degree)
   - **Degree Centrality**
   - **Community Structure**
     - Full graph: **Connected Components** (coarse)
     - Sampled graph: **Label Propagation (LPA)** (finer communities)
   - **Mutual Friendships** (reciprocal edges)
   - **Shortest Path** between selected users (BFS)
   - **Approximate Diameter & Average Path Length** (sampled/giant component, undirected)
5. **Attribute-based analysis** (e.g., influence vs age, gender, region)
6. Reflection: **What worked / what didn’t** at Pokec scale in Colab

> Note: Some heavy algorithms (full-graph LPA, full-graph shortestPaths, full-graph PageRank) can exceed Colab Free resources. For those, the notebook uses sampling/approximations and documents the limitations.

---

## Repository / Files

Typical deliverable structure:

