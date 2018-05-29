* as in the TMSEG Github wiki, download git lfs https://git-lfs.github.com/
* download the UniRef90 (12GB) from UniProt download page (http://www.ebi.ac.uk/uniprot/database/download.html)
    * suggest using Free Download Manager (smile)
* RECOMMENDED SEARCH DATABASES
   * human proteins : download all vertebra UniRef90 fasta sequences using uniprot/uniref
   * yeast proteins : download all fungi UniRef90 fasta sequences using uniprot/uniref
   * E. coli proteins : download all gram negative UniRef90 fasta sequences using uniprot/uniref

* download BLAST exe. Install.

* WINDOWS: add the BLAST bin directory to your system environmental variables, and test by running
    * psiblast -help
 
* (don't??) run the makeblastdb in colorconsole, as it can give an error due to "-" characters!

* makeblastdb –in vertebra90.fasta -dbtype "prot"
   * For uniref90 this can take ~1 hour, depending on your system.

* create a folder with a fasta file for each protein in your protein list, for which you want a TMSEG prediction
* use the run_psiblast_on_fasta_queries_in_folder 
   * create a folder with a fasta file for each protein in your protein list, for which you want a TMSEG prediction
   * the funtion runs PSIBLAST, and converts the full output into tarballs that can be used for other purposes later, if desired
   * move TMSEG output text files to appropriate "predictions" subfolder, e.g. "D:\databases\predictions\Q9\Q99393_TMSEG.txt"

You could alsofollow the BLAST instructions on the TMSEG page of the Rostlab wiki.
But ADD:
1) num_threads to a higher value (note BLAST doesn't scale well, the hard-drive quickly becomes limiting, so usually after 10 there isn't usually much improvement)
![psiblast_time_vs_threads](https://github.com/teese/eccpy/blob/master/docs/images/psiblast_time_vs_threads.png)
2) output the normal PSSM and the XML, not just the ascii pssm
3) add a maximum number of target sequences, if desired (~3000 is probably enough)

* Run TMSEG using the PSIBLAST PSSM as input, as in the TMSEG instructions.
* When "TMSEG" is listed as the "TM_def" for that list of proteins, korbinian will look for the TMSEG prediction
   * preferentially the originial TMSEG output file:
```
    SEGMENT	START	END	RI
    INSIDE	1	19
    TRANSMEM	20	38	7
    OUTSIDE	39	45
    TRANSMEM	46	64	7
    INSIDE	65	88
    TRANSMEM	89	110	7
    OUTSIDE	111	114
    TRANSMEM	115	134	7
    INSIDE	135	181
    > Q99382
    MAGKAGRKQASSNAKIIQGLYKQVSLFLGMAIVRLFISRKV
    1111111111111111111
    HHHHHHHHHHHHHHHHHHH222
```

* If the original TMSEG file is not there, it will search for the shorter "TMSEG_fastastyle.txt", which has only the fastastyle topology.
    * e.g. D:\databases\predictions\B4\B4DPP4_TMSEG_fastastyle.txt
```
    > Q99382
    MAGKAGRKQASSNAKIIQGLYKQVSLFLGMAIVRLFISRKV
    1111111111111111111
    HHHHHHHHHHHHHHHHHHH222
```

* for korbinian, TMSEG is a filter and a topology determination
    * proteins will be excluded if they do not contain a TMD region
    * TMD start and end will be determined from TMSEG