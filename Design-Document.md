## Overview
This project is a collaboration between bioinformatics students in COMP 383/483 and the Barefield Lab of Loyola University Chicago's Health Sciences Campus (https://www.barefieldlab.org). The Barefield Lab, led by Dr. David Barefield, seeks to understand how genetic mutations and gene expression differences give rise to serious heart health issues. Improper muscle contraction within the heart is one of the lab's current areas of interest.

The overall goal of our project is to build a pipeline to analyze scRNA-Seq data from the mouse heart. We are aiming to quantify and compare the expression levels of genes that are known to be implicated in muscle contraction in individual muscle cells in the heart. Traditional bulk RNA-Seq analysis approaches utilize average expression levels of genes, but this can lead to inappropriate assumptions that all cells within a cluster express genes in a homogeneous manner. By utilizing scRNA-Seq analysis to output the relative expression levels of muscle contraction genes in individual muscle cells, we can begin to understand the differences in gene expression levels between individual cells. Additionally, we can assess which genes tend to be expressed together--and which genes are rarely expressed together. This will provide valuable insight into the genes that must be expressed together in muscle cells to promote proper heart contraction.

**The general workflow is as follows:**
1. Retrieve data from GEO.
2. Quantify gene expression levels.
3. Select for muscle cells, filtering out other cell types, by utilizing the expression levels of muscle marker genes (Myh6 and Actc1).
4. Calculate the average expression levels of 20-30 muscle contraction genes (specifically in the muscle cells).
5. Calculate the relative expression levels of the 20-30 muscle contraction genes in individual cells compared to the population average.
6. Output these findings to a well-organized table for additional analysis.


## Context
Physicians have long understood that proper muscle contraction is critical to the overall function of the heart. The genetic basic behind muscle contraction in the heart, however, is still an active area of research. Historically, researchers had assumed that the cells within a cluster, such as the muscle cells involved in heart contraction, were relatively homogenous in regard to gene expression. Health conditions, therefore, were assumed to be the result of genetic mutations or gene expression issues that were consistent across all of the cells in a cluster. With the rise of scRNA-Seq technology, we are now able to compare the expression levels of genes in individual cells, which has begun to challenge this assumption of homogeneity. Through selecting for muscle cells in a scRNA-Seq dataset, we will be able to assess the true level of homogeneity present in the muscle tissue of the mouse heart. In doing so, we can determine which (potentially different) combinations of genes must be expressed together to allow the heart to contract normally. 

Working with scRNA-Seq data is typically more complicated than working with bulk RNA-Seq data. An initial challenge we will have for this project is specifically selecting for our cells of interest: muscle contraction cells within Zones II and III of the heart. Doing so will require clustering and filtering of data by utilizing the expression levels of known marker genes. Once this has been performed, the remaining computational tasks will be relatively straightforward.

<img width="766" alt="Screen Shot 2024-03-15 at 7 10 02 PM" src="https://github.com/madelinehakala/mouse-heart-scRNA-seq-analysis/assets/117949834/ffd0178a-6e30-4b97-a0e9-445dabcc00f2">


## Goals & Non-Goals
At its core, this is a very data-driven project. Therefore, our final pipeline will be built specifically for the scRNA-Seq mouse heart dataset that we are using. While, time-permitting, we may update the pipeline to be more readily generalizable for other projects, our main goal is data analysis, not package-building. Specific goals and non-goals are listed below.

**Goals:**
* Filtering the data to include only muscle cells from Zones II and III
* Determining both average and relative expression levels of 20-30 muscle contraction genes
* Time permitting, conducting basic analysis and visualization using the relative expression levels of the muscle contraction genes

**Non-Goals**:
* Building a pipeline that can be immediately utilized for other projects without changes to the code
* Optimizing the pipeline's efficiency
* Adding significant functionality for the analysis of relative expression levels, once obtained

## Proposed Solution
Our proposed solution involves building a pipeline to quantify the expression levels of genes in individual cells, specifically select for the muscle cells using muscle marker genes, and finally determine the relative expression levels of muscle contraction genes of interest within the muscle cells. This will involve significant preprocessing to quantify and filter data.

<img width="969" alt="Screen Shot 2024-03-15 at 9 42 04 PM" src="https://github.com/madelinehakala/mouse-heart-scRNA-seq-analysis/assets/117949834/772b94e4-8d82-4919-beb4-6cb01e2b47a9">

**A variety of packages and tools will be used to build this pipeline. An ongoing list can be found below:**

* Gene Expression Omnibus (GEO): the database where our data is stored (https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132658)
* Cell Ranger: the analysis pipeline we will use to perform data preprocessing steps (https://www.10xgenomics.com/support/software/cell-ranger/latest)
* Seurat: the package we will use to analyze/cluster our data once it has been preprocessed in Cell Ranger
* Matplotlib/Seaborn: packages we will use for final visualization of our data



**Muscle Contraction Genes of Interest:**

<img width="681" alt="Screen Shot 2024-03-15 at 9 59 38 PM" src="https://github.com/madelinehakala/mouse-heart-scRNA-seq-analysis/assets/117949834/1df51397-3bd7-4715-afc9-9bc759b607fa">



## Milestones
A tentative timeline for the completion of this project is below. Our current plan is to work primarily as a group rather than dividing up the project responsibilities. More specific details will be added on individual responsibilities as they are determined. 

<img width="823" alt="Screen Shot 2024-03-15 at 8 36 02 PM" src="https://github.com/madelinehakala/mouse-heart-scRNA-seq-analysis/assets/117949834/a03bf43b-471f-465d-8bd9-03dcfb0b2757">

