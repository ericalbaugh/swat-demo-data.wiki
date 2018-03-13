Steps for demo data generation on NimbusServer:

1. Clone the aob.json file to a suitable directory on NIMBUSSERVER and copy the aob.json file to the proper octane directory
    * docker cp [HOST DIRECTORY]/aob.json [OCTANE CONTAINER NAME]:/opt/octane/webapps/root/ui/platform/data-populator/data

2. Zip the aob.json file from the above octane directory (.../data)
    * docker exec -it [OCTANE CONTAINER NAME] bash
    * cd /opt/octane/webapps/root/ui/platform/data-populator/data
    * gzip -f aob.json

3. Change the zipped file's permissions (remain in previous directory)
    * chmod 777 aob.json.gz

4. Login to Octane. If you are using a workspace with data already generated, create a new workspace and run the demo data generator in the newly created workspace. Else, run the demo data generator. 

5. Once the demo data is generated, navigate to Backlog and import 'Octane_DemoData_Backlog_Import.xlsx' file. 
