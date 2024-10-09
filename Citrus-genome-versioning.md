<details><summary> 0. Overview </summary>
<p>

Okay, so after annotating almost all the citrus genomes (australis, fortune, fallglo, and fortune), we found that there are PROBLEMS with the genomes :sob::sob::sob:

* Primary and alternate haps do not match in orientation
* Genomes do not match with already established citrus genomes
* Chloroplast and mitochondrial scaffolds are present

This wiki documents fixing all of these problems and versioning the genomes at each step.

</details>
</p>

***

<details><summary> 1. Citrus australis </summary>
<p>

Original genome shared by Khushwant - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/1_caustralis/v1.0.0`

### 1. Primary and alternate orientation matched with trifoliata genome

Analyses base directories -

Primary - `/pickett_flora/projects/citrus/c_australis/analyses/8_correct_orientation_primary`

Alternate - `/pickett_flora/projects/citrus/c_australis/analyses/9_correct_orientation_alternate`

Commands used for primary hap - 
```bash
# looking at the dotplot of australis primary vs trifoliata, we need to reverse comp scaffolds 1 and 5

# extract scaffolds which need to be reversed
vi reverse_chrs.txt
python extract_seqs.py Caustralis_primary_v1.0.0_reformat.fasta reverse_chrs.txt to_be_reversed.fasta correct.fasta

# reverse using seqkit
conda activate seqkit
seqkit seq to_be_reversed.fasta -r -p > reversed.fasta

# join with correct ones
cat reversed.fasta correct.fasta > c_australis_primary_v1.1.0.fasta

# sort by ID
seqkit sort -i c_australis_primary_v1.1.0.fasta > tmp && mv tmp c_australis_primary_v1.1.0.fasta

# check by alignning to trifoliata
conda activate minimap2
minimap2 -t 5 -x asm5 c_australis_primary_v1.1.0.fasta Ptrifoliata_565_v1.3.fa > c_autralis_v1.1.0_vs_trifoliata.paf

# Looks good. copy it to the rifht place
cp c_australis_primary_v1.1.0.fasta ../../../raw_data/new_genomes_092123/1_caustralis/v1.1.0/
```

**v1.1.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/1_caustralis/v1.1.0`

### 2. Removed chloroplast and mitochondrial scaffolds

Analyses base directory - `/pickett_flora/projects/citrus/c_australis/analyses/10_remove_cp_mt`

Commands used - 
```bash
# soft link v1.1.0
ln -s ../../../raw_data/new_genomes_092123/1_caustralis/v1.1.0/*fasta .

# soft link sinensis cp and mt genome
ln -s ../../../c_reticulata/Wilking/analyses/12_check_cp_mt/sinensis_* .

# align primary and alternate to mt and cp genomes
conda activate minimap2
minimap2 -x asm5 c_australis_primary_v1.1.0.fasta sinensis_cp_genome.fasta > c_australis_primary_vs_cp.paf
minimap2 -x asm5 c_australis_primary_v1.1.0.fasta sinensis_mt_genome.fasta > c_australis_primary_vs_mt.paf

minimap2 -x asm5 c_australis_alternate_v1.1.0.fasta sinensis_cp_genome.fasta > c_australis_alternate_vs_cp.paf
minimap2 -x asm5 c_australis_alternate_v1.1.0.fasta sinensis_mt_genome.fasta > c_australis_alternate_vs_mt.paf

# -----------------
# primary hap
# -----------------
ln -s ../../../../quercus_rubra/scripts/extract_seqs.py

vi contam_primary.txt
cat contam_primary.txt | sort | uniq > contam_primary_uniq.txt

python extract_seqs.py c_australis_primary_v1.1.0.fasta contam_primary_uniq.txt contam_primary.fasta c_australis_primary_v1.2.0.fasta

# -----------------
# alternate hap
# -----------------
vi contam_alternate.txt
cat contam_alternate.txt | sort | uniq > contam_alternate_uniq.txt
python extract_seqs.py c_australis_alternate_v1.1.0.fasta contam_alternate_uniq.txt contam_alternate.fasta c_australis_alternate_v1.2.0.fasta

# extract
ln -s ../../../../quercus_rubra/scripts/extract_seqs.py 
python extract_seqs.py c_australis_primary_v1.1.0.fasta contam_primary_uniq.txt contam_primary.fasta c_australis_primary_v1.2.0.fasta
```

**v1.2.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/1_caustralis/v1.2.0`

Final version created for australis which is used for annotation

</details>
</p>

***

<details><summary> 2. Fallglo mandarin </summary>
<p>

Original genomes provided by Khushwant - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/2_fallglo/v1.0.0`

### 1. Internal huge structural variations fixed by Khushwant

we created a new version - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/2_fallglo/v1.1.0`

### 2. Removed chloroplast and mitochondrial scaffolds

Analyses base directory - `/pickett_flora/projects/citrus/c_reticulata/Fallglo/analyses/9_check_cp_mt`

Commands same as australis analyses 

New version - 

**v1.2.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/2_fallglo/v1.2.0`

### 3. Primary and alternate orientation matched with trifoliata genome

Analyses directory - `/pickett_flora/projects/citrus/c_reticulata/Fallglo/analyses/10_correct_orientation`

Commands same as australis

New version - 

**v1.3.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/2_fallglo/v1.3.0`

Final version created for fallglo which is used for annotation

</details>
</p>

***

<details><summary> 3. Fortune mandarin </summary>
<p>

Original genome shared by Khushwant - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/3_fortune/v1.0.0`

### 1. Removed bacterial contamination in Fortune primary

Analysis directory - `/pickett_flora/projects/citrus/c_reticulata/Fortune/analyses/2_check_foreign_contam`

Commands used - 
```bash
# download fcs.py script that will download the db
curl -LO https://github.com/ncbi/fcs/raw/main/dist/fcs.py

# fcs gx singularity image
curl https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/releases/latest/fcs-gx.sif -Lo fcs-gx.sif
export FCS_DEFAULT_IMAGE=fcs-gx.sif

# inspect image
conda activate singularity_3.8.7
singularity inspect fcs-gx.sif

# bash variables
export FCS_DEFAULT_IMAGE=fcs-gx.sif
export GXDB_LOC='/pickett_flora/projects/citrus/c_australis/analyses/2_check_foreign_contam'

# output dir
mkdir gx_out_primary

# run fcs gx
python3 ./fcs.py screen genome --fasta Fortune-mandarin_primary.genome.reformat.fasta --tax-id 85571 --out-dir ./gx_out_primary/ --gx-db "$GXDB_LOC/gxdb/all"

# --------------
# alternate
# --------------

mkdir gx_out_alternate
cp ../../../../raw_data/new_genomes_092123/Fortune-mandarin_alternate.genome.reformat.fasta .
python3 ./fcs.py screen genome --fasta Fortune-mandarin_alternate.genome.reformat.fasta --tax-id 85571 --out-dir ./gx_out_alternate/ --gx-db "$GXDB_LOC/gxdb/all"
```

Removed contaminated scaffolds from Fortune primary and created a new version - 

**v1.1.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/3_fortune/v1.1.0`

### 2. Internal huge structural variations fixed by Khushwant

New version - 

**v1.2.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/3_fortune/v1.2.0`

### 3. Removed chloroplast and mitochondria scaffolds

Base directory - `/pickett_flora/projects/citrus/c_reticulata/Fortune/analyses/9_check_cp_mt`

Commands same as australis

New version - 

**v1.3.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/3_fortune/v1.3.0`

### 4. Orientation matches trifoliata genome

Base directory - 

Commands same as australis

New version - `/pickett_flora/projects/citrus/c_reticulata/Fortune/analyses/10_correct_orientation`

**v1.4.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/3_fortune/v1.4.0`

Final version created for fortune which is used for annotation

</details>
</p>

***

<details><summary> 4. Wilking mandarin </summary>
<p>

Original genomes shared by Khushwant - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/4_wilking/v1.0.0`

### 1. Two Scaffold_3 in wilking primary, corrected

New version created

**v1.1.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/4_wilking/v1.1.0`

### 2. Fixed inversions, translocations by Khushwant and orientation same as trifoliata

Analyses base directories -

Primary - `/pickett_flora/projects/citrus/c_reticulata/Wilking/analyses/10_reverse_order_primary`
Alternate - `/pickett_flora/projects/citrus/c_reticulata/Wilking/analyses/11_reverse_order_alternate`

New version created

**v1.2.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/4_wilking/v1.2.0`

### 3. Removed mitochondria and chloroplast scaffolds

Base directory - `/pickett_flora/projects/citrus/c_reticulata/Wilking/analyses/12_check_cp_mt`

New version created

**v1.3.0** - `/pickett_flora/projects/citrus/raw_data/new_genomes_092123/4_wilking/v1.3.0`

Final version created for fortune which is used for annotation

</details>
</p>

***
