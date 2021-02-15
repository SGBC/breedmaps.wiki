# Structural variants(Delly)

- ##INFO=<ID=IMPRECISE,Number=0,Type=Flag,Description="Imprecise structural variation">
- ##INFO=<ID=PRECISE,Number=0,Type=Flag,Description="Precise structural variation">

- grep -c -w "PRECISE" BTA126_L1_SV.vcf # gives an account of precise SV found 
- grep -c -w "IMPRECISE" BTA126_L1_SV.vcf # viceversa

