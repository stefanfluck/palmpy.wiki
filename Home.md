[[https://github.com/stefanfluck/palmpy/blob/master/docs/palmpy-documentation.assets/drawing-1590586285799.svg]]

# palmpy Framework V1.0 Documentation

**Author**: Stefan Fluck

Quick References: 
- tbd

## Table of Contents:

testlink:
[Installation target](Installation)  
[package header on installation page](Installation#package)  
[test title 2 header on installation page](Installation#test-title-2)  

## Introduction 

Welcome to palmpy! This useful collection of code will help you create static files for your PALM simulation. The code collection and this documentation assists you in the following tasks:

- PALM static driver file generation
  - transform raster data and shapefiles into PALM-readable format
- PALM dynamic driver file generation
  - COSMO data preprocessor scripts to make them usable with INIFOR
- Runtime progress plot
  - plotting routine for *tmp/casename.id/RUN_CONTROL* data

...with a clear focus on the first task, as it is clearly the most labor-intensive and tedious step of them all. Part of the framework are also supporting files, such as conda environment setup files and bash routines, that support PALM simulation activities in general. Furthermore, this documentation is set up to be a helpful source of information regarding many operations around PALM, be it from geodata handling, to regridding operations and more. Refer to the Table of Contents above for a full overview of the contents.

This framework is the result of a master thesis at the Center for Aviation, ZHAW School of Engineering in Winterthur and is work in progress beyond the project deadline.

**DISCLAIMER:** No liability is assumed regarding the correctness of the provided routines. Users shall check the behavior and the produced results careful. The reporting of bugs is highly appreciated.

## Overview

There are multiple componentes to this framework, namely

- the *palmpy* python package
- the *make_static* python script
- supporting bash scripts 
  - COSMO data preprocessing for INIFOR
  - Plotting scripts

The palmpy python package and the make_static script are tightly linked, as the make_static script will call palmpy functions during static file generation. Therefore, this documentation will mainly contain descriptions regarding these two components. The supporting bash scripts serve particular stand-alone purposes that are straightforward and do not require an indepth discussion.

In a first step, in the chapter [palmpy Python Package Description](#palmpy Python Package Description) the python package itself will be described from its [installation](#Installation of palmpy) to its contents and purpose of each [submodule](#palmpy Submodules).

Following that, the [make_static script](#PALM Static Driver Generation with palmpy) is described in detail. This includes outlining the [required data](#Possibilites and Required Data), the required steps to [preprocess this data](#Geodata Preprocessing), a detailed flowchart about the [inner workings of the script](#make_static Script) and the actual process of [operating the script with a namelist](#Namelist).

The [Further Information](#Further Information) section acts as a knowledge base regarding various topics around PALM. As preparing a large-scale forcing of PALM with COSMO data may be difficult for new users, the section [Dynamic Driver Generation with INFOR](#Further Information) will provide guidance. Furthermore, information about [3D visualizations](#VAPOR Visualization), [lessons learned](#PALM Simulation Lessons Learned) about PALM and multiple useful [code snippets](#Useful Code Snippets) are also part of this section. Finally, guidance is given on how to perform certain geodata [preprocessing steps in QGIS](#QGIS Operations Examples).



**Reasons for this Choice of Setup**

The goal of the master thesis behind this framework was to create a code structure that will facilitate the simulation setup in the future. Therefore, a way needed to be found that allows the efficient creation of new static driver files, while still providing enough flexibility to incorporate individual changes to the files. This was achieved by selecting Python as a base for the whole framework and outsource the most important functions of the static generation process into a python package. In this way, one could either use the provided make_static script to generate a static driver file, or one could just make use of palmpy functions and use the make_static script as a starting point for individual changes. The chosen approach therefore allows for maximum flexibility, while still providing an almost one-button-pushing solution that enables faster turnover times. Looking at the future, the provided code structures would, with some tweaks and a choice of sensible geodata, theoretically allow an automated execution of all steps and therefore a simulation on any spot on earth with a few clicks. 
