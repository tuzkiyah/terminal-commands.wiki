### Download and Install Google Chorme on Ubuntu 20.04 LTS


Step 1. First install the gdebi and wget packages. By using gdebi to install Google Chrome browser we also ensure that any possible package  
        prerequisites are met during the installation: 


        `$ sudo apt install gdebi-core wget`


Step 2. Download the Google Chrome browser package:


        `$ wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb`


Step 3. Use gdebi command to install the prevously downloaded Google Chrome package:


         `$ sudo gdebi google-chrome-stable_current_amd64.deb`


Step 5. Use your GUI menu to start the Google Chrome browser or simply start it by executing the below command from your terminal:


         `$ google-chrome`



