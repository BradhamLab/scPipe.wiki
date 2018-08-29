As scPipe uses SnakeMake as its workflow manager. To configure runs, SnakeMake generally requires a configuration file: scPipe requires two. The first configuration file, `config.yaml` (found in the `files` subdirectory) points to a run-specific configuration file, and specifies the desired output from the current run. This allows users to have multiple configuration files for different runs, without the need to continually re-write large configuration files, or point SnakeMake to different files. The expected format for both this "master" configuration file, and the run-specific configuration file are detailed below.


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
