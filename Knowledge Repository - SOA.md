The below steps will help you to un-deploy the SOA composites when the soa-infra application is down.
1. First check the soa logs and identify which composite is causing the problem

2. Download and copy the ShareSoaInfraPartition.ear file to $MWHOME/Oracle_SOA/common/bin

3. Execute $MWHOME/Oracle_SOA/common/bin/wlst.sh
connect()

4. Provide username, password and server URL

5. Run the below command to deploy ShareSoaInfraPartition.ear
deploy('ShareSoaInfraPartition','ShareSoaInfraPartition.ear',upload='true')

6. Now run the below command by changing the "toLocation" ('/fmw11g/Middleware' is some location path on SOA machine)
exportMetadata(application='ShareSoaInfraPartition',server='AdminServer',toLocation='/fmw11g/Middleware',docs='/deployed-composites/deployed-composites.xml')
A deployed-composites folder will be created at "toLocation" path with deployed-composites.xml in it

7. Delete the composite which is causing the problem from deployed-composites.xml and save the file.
Delete the composite which is causing the problem from deployed-composites.xml and save the file
for example Followup composite like below:

<composite-series name="default/Followup" default="default/Followup!1.0">
<composite-revision dn="default/Followup!1.0" state="on" mode="active" location="dc/soa_1ab4a4db5a27-435c-93de-1cd5bed3c52c">
<composite dn="default/Followup!1.0*soa_1ab4a4db-5a27-435c-93de-1cd5bed3c52c" deployedTime="2014-12-03T10:47:00.796+08:00"/>
</composite-revision>
</composite-series></composite-series> 

8. Now run the below command by changing the "fromLocation" (this should be the same location as previous)
importMetadata(application='ShareSoaInfraPartition',server='AdminServer',fromLocation='/fmw11g/fmw1115/Middleware',docs='/deployed-composites/deployed-composites.xml')

9.Now bounce your server and the composite will not be deployed by SOA when it comes up and hence that should bring your soa-infra up.
