## Preparing an input file

An input file should be a tab-separated read-count table, where rows correspond to genes, and columns correspond to individual cells. The file should have a header with cell labels.

For our example we will use mES cell data [1] for cells in different cell cycle stages. Example file can be found <a href="http://example.com/" target="_blank">here</a>. The top three lines of the file are:

```
GeneID	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G1	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M	G2M
ENSMUSG00000000088	317	419	396	39	466	159	343	280	506	124	57	420	142	30	246	316	227	73	34	71	124	257	426	84	52	78	27	87	25	131	11	13	12	126	59	204	30	49	55	15	62	106	79	70	294	21	61	27	100	24	463	275	256	176	553	349	1044	295	334	488	700	652	350	188	220	350	360	1570	594	836	481	395	1479	165	158	190	251	186	149	157	229	517	376	349	143	157	252	47	168	99	166	101	93	560	300	132	346	403	125	136
ENSMUSG00000000740	404	327	334	47	336	132	690	592	584	234	568	327	546	260	290	455	365	264	198	225	258	556	1097	265	205	272	120	163	183	338	75	92	143	324	262	813	266	48	273	48	436	342	351	125	330	136	94	72	442	98	920	577	508	155	1467	744	2097	1209	868	858	728	1033	445	454	418	421	790	2873	938	1408	867	180	2465	331	717	237	274	420	309	327	353	993	923	781	730	424	494	297	385	502	509	388	415	1317	836	661	498	1370	550	509
...
```

The first one is a header, which specifies cell labels (either G1 or G2M), and the next two are read counts of two genes: `ENSMUSG00000000088` and `ENSMUSG00000000740`.

_Note: Input file can have more than two samples (labels) of cells._


## Preparing a control file

Control file is used to establish a significance level for the analysis. The idea is to split one of the cell samples into two and perform the analysis. The lowest p-value from analysis of a split sample will give a threshold that correspond to a biological variation within a sample. Therefore, during analysis all genes with a p-value significantly smaller than the threshold can be considered differentially expressed.

A control file can be created by using `makeControl.py` which has the following syntax: 

```
python makeControl inputFile outputFile label
```