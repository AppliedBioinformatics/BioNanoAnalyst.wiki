This is a tutorial page helping users to quickly get familiar with BioNanoAnalyst.

Steps:
1. Select a reference genome in fasta/fa/fna format (required). 
2. Option 1 is not available in Windows system. If using raw BioNano reads (Option 1), please make sure "scripts" folder, "Assembler" and " RefAligner"  are avaiable in your computer (see below for more detailed instructions). 
For this option, a raw BioNano bnx file obtained from BioNano Irys platform is required. After importing the bnx file and setting the parameters, the assembly and alignment will be started. Note: this step can take a while based on your input files and the chosen settings. We recommend to run this step on a cluster if you have a big dataset (>100Mb). For your convenience, you may use our another script to run this: https://github.com/AppliedBioinformatics/runBNG.
3. If using aligned BioNano data (Option 2), an xmap file and the corresponding reference cmap and query cmap files are needed.
4. Before beginning the analysis, a confidence score should be specified (≥0).
5. To start the analysis, click the "Analyse" button, BioNanoAnalyst will run and the "Job status" panel will immediately show the job status as "Running" in blue colour or "Finished" in green colour. Note: When BioNanoAnalyst is running, it may temporarily stop responding due to the heavy computing load. If this occurs, please let BioNanoAnalyst run and do not perform any action within the program.
6. After the "Job status" indicates "Finished", the tabs in the top right panel show the results of mapping for each stop of the workflow, as a table of summary statistics and as a pie chart. A plot of the mapping results across all sites analysed is available via the bottom panel.
7. To view the summary mapping plot for a contig of interest, select a contig from the drop-down menu in the "Mapping Plot" panel. A copy of the plot shown can be saved to a specified directory; alternatively all contig plots can be saved using the "Save all plots" button.
Setting up an analysis using raw BioNano data:
1. BioNanoAnalyst provides two options for analysing BioNano data in Linux/Unix system and macOS system. If you want to use raw BioNano data (Option 1), please download the BioNano tools "Assembler", "RefAligner" and the "scripts" folder from BioNano Genomics:
http://bionanogenomics.com/support/software-updates/
2. Install or decompress "Assembler" and "RefAligner" on your local computer and move them into a single folder, making sure the applications are not renamed and are executable. The folder containing these applications will need to be indicated under Option 1 -> Settings -> Tools for the analysis to run.