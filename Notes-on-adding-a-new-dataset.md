Instructions for adding new data to nansen-cloud (relative to an installation DIR)

1. Install nersc-vagrant, following https://github.com/nansencenter/nersc-vagrant  
 cd $DIR  
 git clone https://github.com/nansencenter/nersc-vagrant  
 cd nersc-vagrant  
 vagrant up develop                    (but note only "vagrant up" on github's nersc-vagrant page)  

2. Add some aliases to the virtual machine  
 vagrant up develop  
 vi .bashrc
 /# for personal aliases  
 alias   vib='vi ~/.bash_aliases'  
 alias   lst='ls --color=auto --indicator-style=none -al'  
 alias   lss='ls --color=auto --indicator-style=none -C'  
 alias    ls='ls --color=auto --indicator-style=none -aC'  
 alias  clid='cd /home/vagrant/shared/develop_vm/nansen-cloud; lst'  
 alias  clic='cd /home/vagrant/shared/develop_vm/nansen-cloud/nansencloud/ingest_gnssr; lst'  
 exit (leave both vi and the virtual machine)

3. Use another subdir as the template for the new data (again outside the virtual machine)  
 cd $DIR/nersc-vagrant/shared/develop_vm/nansen-cloud/nansencloud  
 cp -r ingest_lance_buoys ingest_gnssr  
 (then edit the new ingest_gnssr dir)  

4. Add the new data to the list  
 cd $DIR/nersc-vagrant/shared/develop_vm/nansen-cloud/project/project  
 vi settings.py  
 (and augment the list of INSTALLED_APPS)  

5. Perform a unit test or two and a migration (in the virtual machine)  
 vagrant up develop  
 cd $DIR/nersc-vagrant/shared/develop_vm/nansen-cloud/project  
 python manage.py test nansencloud.ingest_lance_buoys  
 python manage.py test nansencloud.ingest_gnssr  
 python manage.py makemigrations  


Notes: Failure no longer occurs after step 1, but when it did, following Alexsander's  
 email of 2016-06-27 (and ignoring further warnings about data downloading), one can:  
 vagrant ssh develop  
 conda install -c ioos proj.4=4.9.1  
 exit  
 vagrant provision develop  