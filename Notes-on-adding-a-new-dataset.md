Instructions for adding new data to nansen-cloud

1. Install nersc-vagrant, following https://github.com/nansencenter/nersc-vagrant  
 git clone https://github.com/nansencenter/nersc-vagrant  
 cd nersc-vagrant  
 vagrant up develop                    (but note only "vagrant up" on github's nersc-vagrant page)  

2. Use another subdir as a template  
 cd vagrant/shared/develop_vm/nansen-cloud/nansencloud  
 cp -r ingest_lance_buoys ingest_gnssr                      (then edit the new ingest_gnssr dir)  

3. Add the APP to the list  
 vi project/project/settings.py  
 see list at INSTALLED_APPS  

4. Perform a unit test or two and a migration  
 python project/manage.py test nansencloud.ingest_lance_buoys  
 python project/manage.py test nansencloud.ingest_gnssr  
 python project/manage.py makemigrations


Notes: Failure no longer occurs after step 1, but when it did, following Alexsander's  
 email of 2016-06-27 (and ignoring further warnings about data downloading), one can:  
 vagrant ssh develop  
 conda install -c ioos proj.4=4.9.1  
 exit  
 vagrant provision develop  