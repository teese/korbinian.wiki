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


Follow the BLAST instructions on the TMSEG page of the Rostlab wiki.

But ADD:

1) num_threads to a higher value (note BLAST doesn't scale well, the hard-drive quickly becomes limiting, so usually after 10 there isn't usually much improvement)
![psiblast_time_vs_threads](https://github.com/teese/eccpy/blob/master/docs/images/psiblast_time_vs_threads.png)
2) output the normal PSSM and the XML, not just the ascii pssm
3) add a maximum number of target sequences, if desired (~3000 is probably enough)

* Run TMSEG using the PSIBLAST PSSM as input, as in the TMSEG instructions.
