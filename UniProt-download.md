* flatfiles are downloaded from UniProt website
* human bitopic
    * `locations:(location:"Single-pass membrane protein [SL-9904]") AND organism:"Homo sapiens (Human) [9606]" AND proteome:up000005640`
* human polytopic
    * `locations:(location:"Multi-pass membrane protein [SL-9909]") AND organism:"Homo sapiens (Human) [9606]" AND proteome:up000005640`

![uniprot_query_and_flatfile_download](https://raw.githubusercontent.com/teese/korbinian/master/korbinian/docs/images/uniprot_query_and_flatfile_download2.png)

# UniRef redundancy reduction method
* save the following in the uniprot/selected folder
   * redundant flatfile (format=text) of all proteins (e.g. List01_redundant_uniprot_flatfile.txt)
   * redundant csv (format=tab) of all proteins (e.g. List01_redundant_list_uniprot_acc.tab
* click the "50%" on the bottom left of the uniprot website to get UniRef clusters

![uniref_cluster_tab_download](https://raw.githubusercontent.com/teese/korbinian/master/korbinian/docs/images/uniref_cluster_tab_download2.png)


* save the following in the uniprot/selected folder
   * csv (format=tab) file of UniRef clusters (e.g. List01_UniRef50_clusters.tab)
* run "create_nonred_uniprot_flatfile_via_uniref" in korbinian
   * creates list of non-redundant proteins (List01_nonred_list_uniprot_acc.csv)
   * copies the non-redundant proteins into a new flatfile (List01_selected_uniprot_records_flatfile.txt)

![uniref90_redundancy_reduction_folder](https://raw.githubusercontent.com/teese/korbinian/master/korbinian/docs/images/uniref90_redundancy_reduction_folder.png)


