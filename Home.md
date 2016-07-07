Additional instructions for adding new data to nansen-cloud (see ingest_newdata branch)

Failure to install (following 'vagrant up develop') no longer occurs, but when it did, following Alexsander's
email of 2016-06-27 (and ignoring further warnings about data downloading), one can:  

vagrant ssh develop  
conda install -c ioos proj.4=4.9.1  
exit  
vagrant provision develop  