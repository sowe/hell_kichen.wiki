Welcome to the hell_kichen wiki!
# Parameters
* -t = time
* -j = job file (ktr or kjb)
* -l = bug level
* -e = dynamic environment (please see the section environment)
* -p = path of pdi
* -ln= path of log folder

# environment
Many times we need a different environments for this reason we development a new feature , can i load dynamically. 
For this reason create a new folder like environments with trhee files:
* *hellKichent.properties
* ** kettle_log
* ** kettle_pdi 
* *ln -s kettle.properties ./kettle/kettle.properties
* *jdbc.properties