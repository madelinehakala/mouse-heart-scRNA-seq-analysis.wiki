## Overview
This project is a collaboration between bioinformatics students in COMP 383/483 and the Barefield Lab of Loyola University Chicago's Health Sciences Campus (https://www.barefieldlab.org). The Barefield Lab, led by Dr. David Barefield, seeks to understand how genetic mutations give rise to serious heart health issues. Improper muscle contraction within the heart is one of the lab's current areas of interest.

The overall goal of our project is to build a pipeline to analyze scRNA-Seq data from the mouse heart. We are aiming to quantify and compare the expression levels of genes that are known to be implicated in muscle contraction in individual muscle cells in the heart. Traditional RNA-Seq analysis approaches utilize average expression levels of genes, but this can lead to inappropriate assumptions that all cells within a cluster express genes in a homogeneous manner. By outputting the relative expression levels of muscle contraction genes in individual muscle cells, we can begin to understand the differences in gene expression levels between individual cells. Additionally, we can assess which genes tend to be expressed together--and which genes are rarely expressed together. This will provide valuable insight into the genes that must be expressed together in muscle cells to promote proper heart contraction.

**The general workflow is as follows:**
1. Retrieve data from GEO.
2. Select cells from Zones II and III.
3. Quantify gene expression levels.
4. Select for muscle cells, filtering out other cell types, by utilizing the expression levels of muscle marker genes (Myh6 and Actc1).
5. Calculation the average expression levels of 20-30 muscle contraction genes (specifically in the muscle cells).
6. Calculate the relative expression levels of the 20-30 muscle contraction genes in individual cells compared to the population average.
7. Output these findings to a well-organized table for additional analysis.

![images](https://github.com/madelinehakala/mouse-heart-scRNA-seq-analysis/assets/117949834/2ae6cf97-4b35-4da0-ba93-aa76b2999e7d)

## Context
Physicians have long understood that proper muscle contraction is critical to the overall function of the heart. The genetic basic behind muscle contraction in the heart, however, is still an active area of research. Historically, researchers had assumed that most cell clusters, including the muscle cells involved in heart contraction, were relatively homogenous in regard to gene expression. Health conditions, therefore, were assumed to be the result of genetic mutations or gene expression issues that were consistent across all the cells in a cluster, such as the muscle cells in the heart. With the rise of scRNA-Seq technology, we are now able to compare the expression levels of genes in individual cells, which has begun to challenge this assumption of homogeneity. Through selecting for muscle cells in a scRNA-Seq dataset, we will be able to assess the true level of homogeneity present in the muscle tissue of the mouse heart. In doing so, we can determine which (potentially different) combinations of genes must be expressed together to allow the heart to contract normally.

<img width="766" alt="Screen Shot 2024-03-15 at 7 10 02 PM" src="https://github.com/madelinehakala/mouse-heart-scRNA-seq-analysis/assets/117949834/ffd0178a-6e30-4b97-a0e9-445dabcc00f2">



## Goals & Non-Goals
**Goals:**
* Update the previously-created pipeline to select for cells from Zones II and III
* Select for muscle cells within Zones II and III by utilizing muscle cell marker genes
* Determine average expression levels of 20-30 muscle contraction genes
* Calculate relative expression levels of 20-30 muscle contraction genes for each individual muscle cell
* Time permitting, conduct additional analysis and data visualization using the calculated relative expression levels

**Non-Goals**:
* Creating a pipeline that is widely-applicable
* Optimizing the pipeline's efficiency
* Conducting significant analysis once the relative expression levels are determined

## Proposed Solutions
* INSERT HERE

## Milestones
A tentative timeline for the completion of this project is below. More specific details will be added on individual responsibilities as they are determined.

<img width="823" alt="Screen Shot 2024-03-15 at 8 00 17 PM" src="https://github.com/madelinehakala/mouse-heart-scRNA-seq-analysis/assets/117949834/7bcdffee-73b6-4f42-8804-cf47623c8afd">

