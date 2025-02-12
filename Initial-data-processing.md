Working on the eDNA VM: ```diana.baetscher@161.55.97.134```

Data files from both MiSeq runs combined here: ```/genetics/edna/rawdata/202502_saildrone```

Working directory here: ```/genetics/edna/workdir/saildrone```

Remove primers with cutadapt
initiate conda environment


# default conda environments:
#
base                  *  /opt/anaconda         base enviroment holds most of the tools you will likely need
bowtie                  /opt/anaconda/envs/bowtie    includes bowtie2,  as this installs and overrides the system Perl language, bowtie2 is not included in the base env

For further information on using conda and environments,  read the
README-conda.md   file in your home directory

You can create personal conda environments by using the --prefix command:

conda create --prefix ~/bio-env biopython  # create bio-env enviroment and install biopython
conda activate ~/bio-env   # activate personal environment.
conda deactivate    # deactivate current enviorment, and return to base env.






```
# set DATA= to the directory with the rawdata files
DATA=/genetics/edna/rawdata/20240418_furseals_eDNA

# below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
echo "${NAMELIST}"

# this provides the "basename" for the files, each of which has a read 1 and read 2

# Iterate over all elements in the above array
for i in ${NAMELIST}; do
   cutadapt --error-rate 0.2 --discard-untrimmed -g GCCGGTAAAACTCGTGCCAGC -G CATAGTGGGGTATCTAATCCCAGTTTG -o trimmed_errorRate/${i}_R1.fastq.gz -p trimmed_errorRate/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
done > cutadapt_errorRate.out
```