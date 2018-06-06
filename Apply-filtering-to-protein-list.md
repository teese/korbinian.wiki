* run prepare_protein_list in korbinian. This modifies the "parsed csv" to create the "list csv"
   * replaces existing (e.g. UniProt) transmembrane topology with topology from other sources (e.g. TMSEG, or SCAMPI)
   * adds the file locations (e.g. location of homologue xml file)
   * slices out TMD region
   * calculates TM and nonTM (EM) lipophilicity
   * filters to remove proteins whose "TM01" may actually be a signal peptide (SignalP filter)
   * filters to remove proteins that are not judged to be membranous by a second algorithm (SCAMPI_single filter)
   * filters to remove proteins with an unexpected number of TMDs (e.g. polytopics in a single-pass dataset), based on your min_TMDs and max_TMDs settings in the lists tab
   * filters to remove proteins with "X" in the sequence
   * saves a summary of number of proteins remaining after each filtering step (e.g. "D:\databases\summaries\12\List12_prot_list_summary.csv")