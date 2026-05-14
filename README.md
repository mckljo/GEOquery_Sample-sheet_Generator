# Sample sheet generator using GEOquery

Mickle MJ

Accessing GEO datasets are an essential part of any bioinformatics project however rarely does a dataset come with a sample sheet which tells you the basename, file name/path, sample ID, sentrix ID, sentrix position and important features such as disease phenotypes.

I made a basic sample sheet generator that extracts information using the file names from pulled idat files, there is some customisation to add phenotype data to use for model fitting, clustering etc. Users should know how they want to group the data.

The back-end components are functions which are ran first, then the next section is where users input file outputs, phenotype extraction (explore data first) and lastly the sample sheet is generated.

Basic outline

- save_path \<- "/Path/to/your/output/"

<!-- -->

- Download the GEO expression files.

- Pull the Red‑channel IDATs into that folder.

- Build a simple table linking each file to its sample name and GEO accession.

- Save that table as `Sample_sheet.csv`.
