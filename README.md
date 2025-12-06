jeneeTools
What this package is
jeneeTools is a small R package I made for class. It includes a few basic tools for working with numeric data, like getting a safe mean,
making z-scores, creating a simple summary object, and making a quick histogram. The package is meant to be easy to use and helpful for simple data tasks.

How many functions it has
This package has four main functions:
-safe_mean()
-z_score()
-num_summary()
-plot_hist()

It also has one S3 method:
-print.num_summary()

How many dependencies it uses
The only real external package it uses is ggplot2 for the histogram function.
It also uses a few built-in R functions from the stats package, but those come with base R.

What’s in the DESCRIPTION file
The DESCRIPTION file includes:
the package name
title and version number
my author information
a short description of what the package does
R version it depends on
imports (ggplot2 and stats functions)
the license
encoding
LazyData
Roxygen fields
links to the GitHub repo and issues page

What license it uses
The package uses the MIT License, which is a simple open-source license that lets people use and modify the code as long as they give credit.

What object system it uses
This package uses the S3 object system.

I created:
an S3 class called num_summary
a print method for that class: print.num_summary()
This lets the summary object print in a clean and readable way.
