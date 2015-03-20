In version 11.1.1.6 of Jdeveloper SOA extension, it is often seen that although UI project is to be updated by right clicking on the data control and choosing "Edit Definition", the changes are not reflected correctly. Most disturbing is that the newly added payload (to the BPM task) is not added to payload iterator of the getTaskDetails(String,String,String)' result. 
This is caused by the fact that the definition of the UI project datacontrol is based on the xsd of the BPM task and therefore, the DC is updated by reading the xsd file. Unfortunately, the location of the file in Datacobtrols.xsd is is the physical path of the xsd which is initially created by Jdeveloper. Since we mostly use code management solutions like SVN Sourcesafe etc ... the path become invalid in another check-out of the code.
Example of the xsd based Datacontrol:

**<?xml version="1.0" encoding="UTF-8" ?>**
**<DataControlConfigs xmlns="http://xmlns.oracle.com/adfm/configuration"**
                    **version="11.1.1.61.92" id="DataControls"**
                    **Package="followupui">**
  **<AdapterDataControl id="FollowupUI_Followup"**
                      **FactoryClass="oracle.adf.model.adapter.DataControlFactoryImpl"**
                      **ImplDef="oracle.bpel.services.datacontrol.XSDDataControlDefinition"**
                      **SupportsTransactions="true" SupportsSortCollection="false"**
                      **SupportsResetState="false" SupportsRangesize="false"**
                      **SupportsFindMode="false" SupportsUpdates="false"**
                      **Definition="FollowupUI_Followup"**
                      **BeanClass="FollowupUI_Followup"**
                      **xmlns="http://xmlns.oracle.com/adfm/datacontrol">**
    **<Source>**
      **<XSDDataControl xmlns="http://xmlns.oracle.com/bpel/workflow/task"**
                      **SchemaLocation="file:/C:/JDeveloper/mywork/ForDeployment/HSAOscar_SG_13Feb/HsaOscarBpm/Followup/xsd/FollowupWorkflowTask.xsd"**
                      **RootElement="task"**
                      **rootelementnamespace="http://xmlns.oracle.com/bpel/workflow/task"**
                      **taskLoc="file:/C:/JDeveloper/mywork/ForDeployment/HSAOscar_SG_13Feb/HsaOscarBpm/Followup/Followup.task"**
                      **InitiationTask="false"**
                      **DocumentStoreConfiguration="false"/>**
    **</Source>**
  **</AdapterDataControl>**
**</DataControlConfigs>**

Problem is clear here : taskLoc="file:/C:/JDeveloper/mywork/ForDeployment/HSAOscar_SG_13Feb/HsaOscarBpm/Followup/Followup.task"

To make sure "Edit Definition" -> "Refresh Data Control" works properly, you need to make sure this path is correct.