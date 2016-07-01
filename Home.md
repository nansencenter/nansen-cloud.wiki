Instructions for adding new data to nansen-cloud (relative to a nersc-vagrant installation DIR)

1. Install nersc-vagrant, following https://github.com/nansencenter/nersc-vagrant  
 cd $DIR  
 git clone https://github.com/nansencenter/nersc-vagrant  
 cd nersc-vagrant  
 vagrant up develop                    (cf. only "vagrant up" on github's nersc-vagrant page)  

2. Add some aliases to the virtual machine (optional; done inside the virtual machine)  
 vagrant ssh develop  
 vi .bashrc  
 alias   vib='vi ~/.bashrc'  
 alias   lst='ls --color=auto --indicator-style=none -al'  
 alias   lss='ls --color=auto --indicator-style=none -C'  
 alias    ls='ls --color=auto --indicator-style=none -aC'  
 alias  clic='cd /vagrant/shared/develop_vm/nansen-cloud/nansencloud/ingest_gnssr; lst'  
 alias  clid='cd /vagrant/shared/develop_vm/nansen-cloud; lst'  
 alias   ipp='clid ; python project/manage.py shell'  
 alias   iip='ipython'  
 exit (leave both vi and the virtual machine)  

3. Use an existing subdir as the template for adding new data (outside the virtual machine)  
 cd $DIR/nersc-vagrant/shared/develop_vm/nansen-cloud/nansencloud  
 cp -r ingest_lance_buoys ingest_yournewdata  
 (then edit the files in ingest_yournewdata)  

4. Add the new data to the list (outside the virtual machine)  
 cd $DIR/nersc-vagrant/shared/develop_vm/nansen-cloud/project/project  
 vi settings.py  
 (and augment the list of INSTALLED_APPS with 'nansencloud.ingest_yournewdata',)  

5. Perform a unit test or two and a migration (inside the virtual machine)  
 vagrant ssh develop  
 cd /vagrant/shared/develop_vm/nansen-cloud/project  
 python manage.py test nansencloud.ingest_lance_buoys  
 python manage.py test nansencloud.ingest_gnssr  
 python manage.py makemigrations  


Notes: Failure no longer occurs after step 1, but when it did, following Alexsander's  
 email of 2016-06-27 (and ignoring further warnings about data downloading), one can:  
 vagrant ssh develop  
 conda install -c ioos proj.4=4.9.1  
 exit  
 vagrant provision develop  