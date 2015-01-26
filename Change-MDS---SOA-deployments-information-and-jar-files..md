To download the entire MDS in file format:

In em, Go to:
1- MDS Configuration under SOA Infrastructure -> Administration
2- Use export feature to export metadata configuration files in a zip package.
3- Unzip the package and do your changes:
    - To modify composite related information, find the file: deployed-composites.xml. You can see and change composite deployment related information in this file.
    - To replace the SCA jar file, simply replace the existing one with another version.

4- Zip the MDS package and use the import function to import the settings back to soa-infra.

Another simple way to change soa composite deployment information is using the method described in the [earlier post](https://github.com/alihaddadi/Pactera-HSA/wiki/Change-MDS---SOA-deployments-information-and-jar-files.).