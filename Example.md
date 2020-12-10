## Preparing an input file

An input file should be a tab-separated read-count table, where rows correspond to genes, and columns correspond to individual cells. The file should have a header with cell labels.

For our example we will use mES cell data [1] for cells in different cell cycle stages. Example file can be found <a href="https://github.com/hemberg-lab/D3E/blob/master/example.txt" target="_blank">here</a>. The top three lines of the file are:

```
GeneID	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M
ENSMUSG00000000088	317	419	396	39	466	159	343	280	506	124	57	420	142	30	246	316	227	73	34	71	124	257	426	84	52	78	27	87	25	131	11	13	12	126	59	204	30	49	55	15	62	106	79	70	294	21	61	27	100	24	463	275	256	176	553	349	1044	295	334	488	700	652	350	188	220	350	360	1570	594	836	481	395	1479	165	158	190	251	186	149	157	229	517	376	349	143	157	252	47	168	99	166	101	93	560	300	132	346	403	125	136
ENSMUSG00000000740	404	327	334	47	336	132	690	592	584	234	568	327	546	260	290	455	365	264	198	225	258	556	1097	265	205	272	120	163	183	338	75	92	143	324	262	813	266	48	273	48	436	342	351	125	330	136	94	72	442	98	920	577	508	155	1467	744	2097	1209	868	858	728	1033	445	454	418	421	790	2873	938	1408	867	180	2465	331	717	237	274	420	309	327	353	993	923	781	730	424	494	297	385	502	509	388	415	1317	836	661	498	1370	550	509
...
```

The first one is a header, which specifies cell labels (either G1 or G2M), and the next two are read counts of two genes: `ENSMUSG00000000088` and `ENSMUSG00000000740`.

_Note: Input file can have more than two samples (labels) of cells._


## Preparing a control file

The control file is used to establish a significance level for the analysis. The idea is to split one of the cell samples into two and perform the analysis on the split sample which constitutes a negative control. The lowest p-value from analysis of the split sample will give a threshold that corresponds to the biological variation within a sample. Therefore, during analysis all genes with a p-value significantly smaller than the threshold can be considered differentially expressed (DE).

A control file can be created by using `D3EMakeContol.py` (NB! there is a typo in the name of the script! This should be fixed soon) which has the following syntax: 

```
python D3EMakeContol.py inputFile outputFile label
```

Hence in our case we run:

```
python D3EMakeContol.py example.txt example_control.txt G1
```

which creates an `example_control.txt` by splitting `G1` sample into `G1_1` and `G1_2`:

```
GeneID	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_1	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2	G1_2
ENSMUSG00000000088	317	419	396	39	466	159	343	280	506	124	57	420	142	30	246	316	227	73	34	71	124	257	426	84	52	78	27	87	25	131	11	13	12	126	59	204	30	49	55	15	62	106	79	70	294	21	61	27	100	24
ENSMUSG00000000740	404	327	334	47	336	132	690	592	584	234	568	327	546	260	290	455	365	264	198	225	258	556	1097	265	205	272	120	163	183	338	75	92	143	324	262	813	266	48	273	48	436	342	351	125	330	136	94	72	442	98
```

## Running D<sup>3</sup>E

We can now run D3ECmd.py. In this case we will use the Cramer-von Mises test for comparing the samples (-test 0) and the Bayesian method for fitting parameters (-m 1), which is the default. We will also keep all zeros (-z 0) and perform normalization before the analysis (-n 1), which is also a default.

Run the following command:

```
python D3ECmd.py example.txt example.out G1 G2M -m 1 -t 0 -z 0 -n 1 -v
```

It will create an `example.out` file:

```
#GeneID	a1	b1	g1	GOF1		a2	b2	g2	GOF2		s1	f1	d1		s2	f2	d2		Rs	Rf	Rd		p-value		mu1	cv1		mu2	cv2

ENSMUSG00000000088		1.0229	14.0400	3244.6446	4.2200e-01		3.7867	35.9032	1986.1307	4.5800e-01		241.9102	0.9512	0.0701		57.5835	3.4196	0.0969		-2.0707	1.8460	0.4667	0.0000e+00	0.0000e+00	0.0000e+00		9.7200e-03		215.5876	1.3181		191.0682	0.5228
ENSMUSG00000000740		2.8112	91.6544	14341.6516	3.8300e-01		7.5930	211.1776	11197.9925	3.7400e-01		162.3343	2.7251	0.0302		54.7068	7.3122	0.0359		-1.5692	1.4240	0.2517	0.0000e+00	0.0000e+00	0.0000e+00		2.4100e-01		428.9009	0.6448		388.0428	0.3978
ENSMUSG00000001403		1.5735	88.4500	37323.2370	1.1800e-01		2.8360	42.6517	20635.5373	1.1300e-01		442.5048	1.5454	0.0177		504.1417	2.6601	0.0628		0.1881	0.7835	1.8258	4.9700e-24	0.0000e+00	0.0000e+00		5.6100e-07		653.8042	0.9073		1287.4232	0.6874
...
```

Repeating the same for the control file:

```
python D3ECmd.py example_control.txt example_control.out G1_1 G1_2 -m 1 -t 0 -z 0 -n 1 -v
```

## Filtering DE genes

We can now establish a threshold for DE genes and filter those which are below the threshold by running D3EAnalysis.py which has the following syntax:

```
python D3EAnalyse.py testFileOutput controlFileOutput deOutputFile k
```

where `k` is a threshold modifier, such that only genes with `p-value < threshold * k` will be filtered as DE.

In our case we will run:

```
python D3EAnalysis.py example.out example_control.out example_de.out 0.1
```

which will create an `example_de.out` file with three DE genes:

```
#GeneID	a1	b1	g1	GOF1		a2	b2	g2	GOF2		s1	f1	d1		s2	f2	d2		Rs	Rf	Rd		p-value		mu1	cv1		mu2	cv2

ENSMUSG00000001403		1.5735	88.4500	37323.2370	1.1800e-01		2.8360	42.6517	20635.5373	1.1300e-01		442.5048	1.5454	0.0177		504.1417	2.6601	0.0628		0.1881	0.7835	1.8258	4.9700e-24	0.0000e+00	0.0000e+00		5.6100e-07		653.8042	0.9073		1287.4232	0.6874
ENSMUSG00000002257		0.5495	5.8994	21.0865	6.6400e-06		0.3153	2.3532	101.1578	2.0700e-02		3.9528	0.4971	0.0947		48.1198	0.2748	0.1291		3.6057	-0.8551	0.4468	0.0000e+00	0.0000e+00	0.0000e+00		3.3800e-05		1.5800	3.8194		10.5471	2.1258
ENSMUSG00000005397		0.3901	4.1308	4503.5715	3.5500e-01		1.1843	16.5705	9662.6748	2.4900e-02		1167.0794	0.3549	0.0907		612.8199	1.1036	0.0681		-0.9294	1.6367	-0.4138	0.0000e+00	0.0000e+00	0.0000e+00		4.6500e-05		381.1299	1.6143		628.2767	1.2415
```

## Parallel Processing

Currently D<sup>3</sup>E does not support multithreading, but the running time can be decreased by splitting an input file into a set of files and running analysis in parallel. There are two files in D<sup>3</sup>E folder for providing assistance: `D3ESplitData.py`, which splits an input file and `D3EMergeOutput.py` for merging a set of output files together.

### D3ESplitData.py

`python D3ESplitData.py inputFile label1 label2 outputDir n`

where `n` is a number of genes to put in a single file. For example, if your input file has 22000 genes, setting `n` to 2000 would create 11 files with 2000 genes in each.

_Warning: D3ESplitData.py will normalise the data as it reads through your input file. Therefore when running D3ECmd.py set -n flag to 0._

### D3EMergeOutput.py

`python D3EMergeOutput.py inputDir outputFile label1 label2`

[1] Computational analysis of cell-to-cell heterogeneity in single-cell RNA-sequencing data reveals hidden subpopulations of cells. Florian Buettner, Kedar N Natarajan, F Paolo Casale, Valentina Proserpio, Antonio Scialdone, Fabian J Theis, Sarah A Teichmann, John C Marioni & Oliver Stegle. http://www.nature.com/nbt/journal/v33/n2/full/nbt.3102.html Volume 33 No 2:155 - 160 (2015), Europe PMC 25599176