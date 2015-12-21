# HCP Pipelines
# Version of Tools Used for Pipeline Runs on "Mainline" HCP Data Releases

## Table of Contents

* [Introduction](#intro)
* [Structural Preprocessing](#structural-preprocessing)



-----
<a id="intro">
## Introduction
</a>

The data released by the Human Connectome Project [HCP][HCP] has been processed using 
the scripts in this [repository][repo]. The initial set of pipelines, the Minimal
PreProcessing pipelines are described in [Glasser et al.][GlasserEtAl].

Each pipeline uses a set of tools such as the [FMRIB Software Library][FSL] (a.k.a. 
[FSL][FSL]) and [FreeSurfer][FreeSurfer] to perform its tasks. This document is 
intended to help in understanding and duplicating the results of these runs by
providing a list of the versions of tools used for each of the pipeline runs 
for data released as part of the HCP Data Releases.  In particular, this document
covers the tools used for pipeline runs of data included in the HCP 500 Subjects and 
900 Subjects Data Releases.

-----

<a id="structural-preprocessing">
## Structural Preprocessing
</a>

The first step in processing the released data is to run the Structural Preprocessing Pipeline.

* HCP Pipeline Scripts VERsion: XX.XX
* FreeSurfer Version:
* FSL Version:



-----

<!-- References -->

[HCP]: http://www.humanconnectome.org
[repo]: https://github.com/Washington-University/Pipelines
[GlasserEtAl]: http://www.ncbi.nlm.nih.gov/pubmed/23668970
[FSL]: http://fsl.fmrib.ox.ac.uk
[FreeSurfer]: http://freesurfer.net
