Occasionally the exception:
ORABPEL-30017
Invalid task definition.
The task definition is associated with workflow null.
Make sure that the task definition is available at the specified URL and that it is a valid XML document.

May happen on SOA server. This is caused by an incomplete deployment of composites to SOA server which puts the MDS repository and SOA server un-synced.
Solution:

To get the latest version of all the actively deployed composites run the query:

select processId, processName, domainName, compositeName, revision, scaLabel, compositeDN, label, processType, targetNamespace, status, organizationalUnitId, subType from BPM_CUBE_PROCESS;

And check for the status column. 1 indicates the composite is active and accessed by the task query service and -1 indicates deactivate.

To deactivate a composite forcefully, update this column to -1.