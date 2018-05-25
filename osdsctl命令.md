## Profile operate
### create profile 
    osdsctl profile create '{"name":"default","description":"description"}'
    API response:
    {
        "id": "311f50aa-0ec6-47a8-ae94-567ff884b21b",
        "createdAt": "2018-05-21T11:21:24",
        "updatedAt": "",
        "TenantId": "ef305038-cd12-4f3b-90bd-0612f83e14ee",
        "name": "default",
        "description": "default policy"
   }
### List profile
     osdsctl profile list
     API response:
     [
       {
        "id": "311f50aa-0ec6-47a8-ae94-567ff884b21b",
        "createdAt": "2018-05-21T11:21:24",
        "updatedAt": "",
        "TenantId": "ef305038-cd12-4f3b-90bd-0612f83e14ee",
        "name": "default",
        "description": "default policy"
      }
   ]

### Show profile detail
     osdsctl profile show profileID
     exm:osdsctl profile show 311f50aa-0ec6-47a8-ae94-567ff884b21b
     API response:
    {
        "id": "311f50aa-0ec6-47a8-ae94-567ff884b21b",
        "createdAt": "2018-05-21T11:21:24",
        "updatedAt": "",
        "TenantId": "ef305038-cd12-4f3b-90bd-0612f83e14ee",
        "name": "default",
        "description": "default policy"
    }

### Delete profile
     osdsctl profile delete profileID
     exm:osdsctl profile delete 463e4579-115b-4e7a-95d4-e4f94cf8033f
## Volume operate
### Create Volume
    osdsctl volume create 1 --name=volume001
    API rsponse:
     {
      "id": "ba2e072a-2b79-4ccc-b86c-3c19496e88a6",
      "createdAt": "2018-05-21T11:21:24",
      "updatedAt": "",
      "tenantId": "ef305038-cd12-4f3b-90bd-0612f83e14ee",
      "name": "flowvolume",
      "description": "description",
      "size": 1,
      "availabilityZone": "default",
      "status": "creating",
      "AttachStatus": ""
     }
### List Volume
    osdsctl volume list
    API response:
    [
     {
      "id":"ba2e072a-2b79-4ccc-b86c-3c19496e88a6",
      "createdAt":"2018-05-21T11:21:24",
      "updatedAt":"2018-05-21T11:21:24",
      "tenantId":"ef305038-cd12-4f3b-90bd-0612f83e14ee",
      "name":"flowvolume",
      "description":"description",
      "size":1,
      "availabilityZone":"default",
      "status":"available",
      "poolId":"f912ab11-cb7d-55c1-be34-279eb89efd2a",
      "profileId":"311f50aa-0ec6-47a8-ae94-567ff884b21b",
      "metadata":{
           "lvPath":"/dev/opensds-volumes-default/volume-ba2e072a-2b79-4ccc-b86c-3c19496e88a6"
                },
      "AttachStatus":""
     }, 
     {
      "id":"1bac6dff-32f5-4561-9723-2f7e584af1f4",
      "createdAt":"2018-05-21T11:18:27",
      "updatedAt":"2018-05-21T11:20:13",
      "tenantId":"ef305038-cd12-4f3b-90bd-0612f83e14ee",
      "name":"flowvolume",
      "description":"description",
      "size":1,
      "availabilityZone":"default",
      "status":"deleting",
      "poolId":"f912ab11-cb7d-55c1-be34-279eb89efd2a",
      "profileId":"3d303d2a-26a3-4cbc-aa47-ae8129f199d9",
      "metadata":{"lvPath":"/dev/opensds-volumes-default/volume-1bac6dff-32f5-4561-9723-2f7e584af1f4"},"AttachStatus":""
    }
]
## Create volume snapshot
    osdsctl volume snapshot create $volumeID --name=xxx --description=xxx
    
 for exam:
    osdsctl volume snapshot create de357f40-fc6c-4da2-b9eb-f4f673bdbeb8 --name=snapshot01

##Volume Attachment
### Create Volume Attachment
    osdsctl  volume attachment create '{"volumeId":"d16a3414-efb9-4d69-b73d-0b8b2c881f18"}'
    +----------------+--------------------------------------+
| Property       | Value                                |
+----------------+--------------------------------------+
| Id             | 65257ad1-8927-4c18-9095-7838ade47ebc |
| CreatedAt      | 2018-05-22T11:21:25                  |
| UpdatedAt      |                                      |
| TenantId       | ef305038-cd12-4f3b-90bd-0612f83e14ee |
| UserId         |                                      |
| VolumeId       | d16a3414-efb9-4d69-b73d-0b8b2c881f18 |
| Mountpoint     |                                      |
| Status         | creating                             |
| HostInfo       | {}                                   |
| ConnectionInfo | {                                    |
|                |  "data": {                           |
|                |   "attachment": "attachment"         |
|                |  },                                  |
|                |  "additionalProperties": {           |
|                |   "attachment": "attachment"         |
|                |  }                                   |
|                | }                                    |
+----------------+--------------------------------------+

    