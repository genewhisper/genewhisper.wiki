I think GEMINI is a good tool but for our situation it's not a right one. After couple of days of searching, i figure out that we don't need a whole framework we need the only tool to annotate genomic point of mutation. So found this tool called onotator its the best tool for annotation out there for right now. It's little hard to install but seems working very well it has all info we need, coming wiith all databases including UNIPROT. 

https://portals.broadinstitute.org/oncotator/

I did test file and it seems like everything works fine. I was trying to run our sample.vcf and it doesn't give me c. and p. numbers (looks like not all of the genes in vcf have mutation we have only 24 ...so no result). So i decided to run vcf from 1000G project (6GB file) i went through 30k genes and looks like couple thousand of them have a mutation (you have to scrole down and see that colunm with c. and p. not empty for all cases)

Ken, please take a look at attached files there's 2 folders 1 with my vcf database (you can open it with exel) original vcf here: 

[Attached File](files/report.tar.gz)

ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/release/20110521/ALL.wgs.phase1_release_v3.20101123.snps_indels_sv.sites.vcf.gz

And another one is a test application files i really like the format of input of it its gives all the info without empty fields, so i need your advice on that one.

