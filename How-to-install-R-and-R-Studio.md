Step1: **Install R on Ubuntu 16.04**

* `$sudo apt-get install r-base`

Step2: **Install R Studio on Ubuntu 16.04**
* `$wget https://download1.rstudio.org/rstudio-1.0.136-amd64.deb`
* `$sudo apt-get install gdebi-core`
* `$sudo apt-get install libapparmor1` 
* `$sudo gdebi rstudio-1.0.136-amd64.deb`

Step3: **Install R Studio-server on Ubuntu 16.04**
* `$sudo apt-get install gdebi-core`
* `$wget https://download2.rstudio.org/rstudio-server-1.0.136-amd64.deb`
* `$sudo gdebi rstudio-server-1.0.136-amd64.deb`

Step4: **Launch R Studio-server start**
* Method1: `$rstudio-server start`
* Method2:
![result link](https://github.com/ivan0124/python-programming/blob/master/images/R_20190312_4.png)

Step5: **install package in R Studio-server**
* install.packages('plyr')
* install.packages('digest')
* install.packages('gtable')
* install.packages('reshape2')
* install.packages('scales')
* install.packages('proto')
* install.packages('readr') # CSV file I/O, e.g. the read_csv function
* install.packages('gridExtra')
* install.packages('grid')
* install.packages('GGally')
* install.packages('qcc')

![result link](https://github.com/ivan0124/python-programming/blob/master/images/R_20190312_3.png)

