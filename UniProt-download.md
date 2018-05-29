* flatfiles are downloaded from UniProt website
* human bitopic
    * `locations:(location:"Single-pass membrane protein [SL-9904]") AND organism:"Homo sapiens (Human) [9606]"`
* human polytopic
    * `locations:(location:"Multi-pass membrane protein [SL-9909]") AND organism:"Homo sapiens (Human) [9606]"`

# UniRef redundancy reduction method
* click the "50%" on the bottom left of the uniprot website to get UniRef clusters
* save the following in the uniprot/selected folder
   * redundant flatfile of all proteins (e.g. List01_redundant_uniprot_flatfile.txt)
   * redundant csv (tab) of all proteins (e.g. List01_redundant_list_uniprot_acc.tab
   * csv (tab) file of UniRef clusters (e.g. List01_UniRef50_clusters.tab)
* run "create_nonred_uniprot_flatfile_via_uniref" in korbinian
   * creates list of non-redundant proteins (List01_nonred_list_uniprot_acc.csv)
   * copies out the non-redundant proteins into a new flatfile (List01_selected_uniprot_records_flatfile.txt)

![uniref90_redundancy_reduction_folder](https://raw.githubusercontent.com/teese/korbinian/master/korbinian/docs/images/uniref90_redundancy_reduction_folder.png)


