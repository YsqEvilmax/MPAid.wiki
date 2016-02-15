# Installation

### The MPAid cannot be started! Some files cannot be created.   

This must be caused by that the MPAid was installed on system drive (such as C:\) and the automatic database initialization was denied.    

**Solution:** 

Reinstall after uninstall MPAid.

### It takes a long time to start MPAid and finally it failed with an exception "MSSQL link error!"    

There must be some thing wrong with your local database. Maybe you didn't get the appropriate one installed or the access to local database is disabled.

**Solution:** 

Install MSSQL local databse.

# Using

### Once the "Analyze" button is clicked, the MPAid stop responding.    

The problem is on your language model.    

**Solution:** 

Run "HTK/Batches/ModelEvaluator.bat" directly from your computer and see where is the problem. 