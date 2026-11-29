# TV Show Catalogue Segmentation Using Clustering

**Uncovering Content Patterns Through K-Means and Hierarchical Clustering**

## Project Overview

This project applies unsupervised machine learning techniques to group TV shows based on their content characteristics. The goal is to explore patterns within a TV show catalogue and identify meaningful segments using clustering.

## Objectives

- Prepare and transform catalogue data for clustering.
- Apply K-Means clustering to identify groups of similar TV shows.
- Explore hierarchical clustering using Ward linkage.
- Compare clustering results and examine cluster characteristics.
- Evaluate the impact of removing the number of countries feature.
- Interpret the clusters for potential catalogue organisation and content discovery.

## Features Used

The clustering models use five numerical features:

- Number of seasons
- Release year
- Maturity rating
- Number of genres
- Number of countries

Genre labels, including the Kids' TV tag, are used for interpretation rather than constructing the clusters.

## Methods

- Data cleaning and feature engineering
- StandardScaler
- K-Means clustering
- Elbow method
- Hierarchical clustering
- Ward linkage
- Cluster profiling and comparison

## Key Findings

The analysis explores four clusters and examines how the groups differ in terms of seasons, release year, maturity rating, genres, and country availability.

It also compares K-Means and hierarchical clustering and investigates the influence of the number of countries feature on the clustering results.

## Limitations

The clusters are based on catalogue metadata rather than viewer behaviour, ratings, popularity, or watch history. Therefore, the groups represent similarities in content attributes and should not be interpreted as audience preference segments.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Project Notebook

Explore the complete analysis, code, visualisations, and findings in the Jupyter Notebook included in this repository.
