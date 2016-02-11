# Running Environment
Microsoft .net framework 4.5 above

# Before Installation
1. Make sure you have more than 200 MB spare storage on your local machine.
2. ** Avoid installing MPAid on your system drive (such as C:\>) **, otherwise you will fail to create database automatically because MPAid will create & detele some files during run-time and these actions are strongly limited by your OS (operating system).
 
# Install MPAid
Double click setup.exe to start to install MPAid.

# Before Running
1. After successful installation of MPAid, please check "%Root%Prerequisites" folder before your running.  
1. The MPAid is using ** SQL Server LocalDB **, therefore, please install the appropriate version of "SQL Sever Express 2012 LocalDB" on your local machine before you run the MPAid.
2. The MPAid has HTK embedded in as a speech recognition component. To use the functions associated with speech recognition, please install ** ActivePerl ** first, which is actually required by HTK. 

# Run MPAid
1. Double click MPAid.exe in "%Root%" folder to run.
2. default account:
user: admin
psw: admin
3. Be patient if it is your first time to run MPAid on your local machine, because the MPAid will ** take seconds to create a database automatically and initialize it **.
