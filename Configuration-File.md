## Introduction

As scPipe uses SnakeMake as its workflow manager. To configure runs, SnakeMake generally requires a configuration file: scPipe requires two. The first configuration file, `config.yaml` (found in the `files` subdirectory) points to a run-specific configuration file, and specifies the desired output from the current run. This allows users to have multiple configuration files for different runs, without the need to continually re-write large configuration files, or point SnakeMake to different files. The expected format for both this "master" configuration file, and the run-specific configuration file are detailed below.

### Master Configuration File

The master configuration file for scPipe should be a `.yaml` file with the name `config.yaml`. It should be located in the `files` subdirectory from the top of the directory. The file expected two entries:

- **config**

  - File path pointing to a run-specific configuration file. Run specific configuration files should also be `.yaml`    files; however, as their location is user-specified, they can be located wherever you like.

  - Example:
    - ```config: "/home/dakota/scPipe/files/pilot_data_config.yaml"```

- **output**

  - Keyword denoting desired output from run. The keyword specifies how much of the workflow to execute before stopping. This is useful when you have multiple sets of `fastq` files from different datasets, wish to process/align them separately, and then combine the data at the count matrix level.

  - Example:
    - ```output: "count_matrix"```

  - Keywords:
    - **alignment**: run qc and alignment steps. Final output will be a read count file for each individual sample.
    - **count_matrix**: combine single counts files into a count matrix. Final output will be a .csv file of the matrix.
    - **multiqc**: run multiqc for qc, alignment, and quantification steps. Output is a directory containing multiqc output.
    - **metadata**: extract metadata, using user-provided regular expressions, from sample names in the count matrix.
    - **combined**: combine count matrices from different alignment runs.
    - **filtered**: quality controlled count matrix, with empty cells and lowly expressed genes filtered out.
    - **normalized**: count matrix with values normalized between samples with batch effects removed.
    - **imputed**: count matrix with imputed zero values. This is the last step of the pipeline, and will result in the same output as passing 'final'
    - **final**: run through the entire pipeline.

## Run-specific Configuration File

The run-specific configuration file contains largely dataset-dependent parameters required by many of the tools used within the pipeline. The file should a `.yaml` file, though because the master configuration file points directly to it, you can place it anywhere on your computer. Many parameters are nested within groups to make the file less unwieldy.

1. **dirs**
The key entry in the run-specific configuration file contains all the directories required for scPipe to run.

```
data_dir: {directory containing sample sub-directories with fastq files}
output_dir: {directory to hold all output folders/files}
log_dir: {directory to hold all log files for analysis steps}
sample_regex: {regex pattern to extract sample names/ids from directory names}
end_denote:
  {string denoter for forward direction}: forward
  {string denoter for backward direction}: backward
fastp_params: {extra parameters for fastp quality control}
treatment_regex: {list of regex patterns to extract experimental treatments from sample names}
bad_threshold: {number of reads to be considered 'bad', default is 50000}
ugly_threshold: {number of reads to be considered 'ugly', default is 250000}
genome_dir: {file path for genome index created by STAR}
gtf: {genome annotations in GTF format}
genome_fasta: {fasta file of genomic sequences}
read_length: {length of reads, x2 read length for paired ends}
star_est_ChrBinsNbits: {whether to estimate the parameter ChrBinsNBits during genome indexing}
star_genome_params: {extra parameters to include in STAR genome indexing}
star_align_params: {extra paramters to include in STAR read alignment}
```
