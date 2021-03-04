# Structural variants(Delly)

- ##INFO=<ID=IMPRECISE,Number=0,Type=Flag,Description="Imprecise structural variation">
- ##INFO=<ID=PRECISE,Number=0,Type=Flag,Description="Precise structural variation">

- grep -c -w "PRECISE" BTA126_L1_SV.vcf # gives an account of precise SV found 
- grep -c -w "IMPRECISE" BTA126_L1_SV.vcf # viceversa

# SVcallers 
- {Manta, BREAKDANCER, Delly, CNVnator, ABySS, HipSTR74, Pindel }
- These are the above potential SV callers that can be used in the future for VCF evaluation.
# Note
- Prior to any structural variant discovery you should therefore evaluate the quality of the data such as the percentage of mapped reads, singletons, 
  duplicates, properly paired reads, and the insert size & coverage distributions. 
- This can be done by tools such as "AlignmentSummaryMetrics" in Picard etc.
