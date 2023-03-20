[TOC]

## AIVOICE-SDK

> AIVOICE-SDK provides aivoice-related functional
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("key","secret");
AiVoiceSdkClient aiVoiceSdkClient = AiVoiceSdkClient.getInstance(apiData);
```
### Query Script List
>Description: Query Script List.

``` java
String appId = "appId";
String result = aiVoiceSdkClient.dialogFlowList(appId,apiUrl);
```
Request Parameters Description:  
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|   Return Data| Array|
| &nbsp;&nbsp;dialogFlowId|Script id | Int|
| &nbsp;&nbsp;name|Script name| String |
| &nbsp;&nbsp;status|State| String |
| &nbsp;&nbsp;createTime|Creation time| String|



Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": [
        {
            "dialogFlowId": 8663,
            "name": "Credit audit - information confirmation - new version 8.12",
            "status": "DRAFT",
            "createTime": "2022-08-09 10:05:45"
        },
        {
            "dialogFlowId": 8682,
            "name": "Credit audit - information confirmation - confirmation of kinship - 8.16",
            "status": "APPROVED",
            "createTime": "2022-08-16 13:40:30"
        }
    ]
}
```

<span style="float:right">[**TOP**](#aivoice-sdk)</span>
<br/>

### Query the List of Available Outbound Lines
>Description: Query the list of available outbound lines.

``` java
String appId = "appId";
String result = aiVoiceSdkClient.channelList(appId,apiUrl);
```
Request Parameters Description:  
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|   Return Data| Array|
| &nbsp;&nbsp;tenantPhoneNumberId|line id | String|
| &nbsp;&nbsp;phoneNumber|Line name| String |



Response Sample：
``` json
{
    "code": "0",
    "msg": "success",
    "data": [
        {
            "tenantPhoneNumberId": "2959",
            "phoneNumber": "Skyline's own line-63"
        },
        {
            "tenantPhoneNumberId": "2958",
            "phoneNumber": "testRealLine"
        }
    ]
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Create AI Outbound Task
>Description: Query the list of available outbound lines.

``` java
OutboundTaskDTO outboundTaskDTO = new OutboundTaskDTO();
outboundTaskDTO.setAppId("appId");
outboundTaskDTO.setName("name");
outboundTaskDTO.setDialogFlowId(1);
outboundTaskDTO.setStartDateTime("startDateTime");
outboundTaskDTO.setEndDateTime("endDateTime");
outboundTaskDTO.setDailyStartDateTime("dailyStartDateTime");
outboundTaskDTO.setDailyEndDateTime("dailyEndDateTime");
outboundTaskDTO.setRobotCount(1);
outboundTaskDTO.setJobPhoneNumberId(1);
List<InactiveTimeDTO> inactiveTimeDTOList = new ArrayList<>();
List<InactiveDateDTO> inactiveDateDTOList = new ArrayList<>();
List<String> daysOfWeekList = new ArrayList<>();
List<String> redialConditionList = new ArrayList<>();
InactiveTimeDTO inactiveTimeDTO = new InactiveTimeDTO();
inactiveTimeDTO.setStartTime("strTime");
inactiveTimeDTO.setEndTime("endTime");
inactiveTimeDTOList.add(inactiveTimeDTO);
InactiveDateDTO inactiveDateDTO = new InactiveDateDTO();
inactiveDateDTO.setStartDate("strDate");
inactiveDateDTO.setEndDate("endDate");
inactiveDateDTOList.add(inactiveDateDTO);
daysOfWeekList.add("MONDAY");
daysOfWeekList.add("TUESDAY");
redialConditionList.add("CALL_LOSS");
redialConditionList.add("NO_ANSWER");
outboundTaskDTO.setInactiveTimeList(inactiveTimeDTOList);
outboundTaskDTO.setInactiveDateList(inactiveDateDTOList);
outboundTaskDTO.setDaysOfWeek(daysOfWeekList);
outboundTaskDTO.setRedial(false);
outboundTaskDTO.setRedialCondition(redialConditionList);
outboundTaskDTO.setRedialInterval(1);
outboundTaskDTO.setRedialTimes(3);
String result = aiVoiceSdkClient.taskAdd(outboundTaskDTO,apiUrl);
```
Request Parameters Description:  OutboundTaskDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|
| name|Task name|Yes|String|
| dialogFlowId|Script ID|Yes|Int|
| mode|There are two ways to start a task. MANUAL is manual startup, which requires calling the startup task interface or manually starting a task on the interface. AUTO is automatic startup, which requires setting the task start time (startTime) to automatically start when creating a task.|Yes|String|
| startDateTime|Task auto-start date. This field is required only when the task start mode is AUTO. It is not required and is invalid at other time.For example, "2021-12-22 00:00:00".|No|String|
| endDateTime|Outbound call end time, such as "2022-02-07 10:00:00"|No|String|
| dailyStartDateTime|Available dialed start time, such as "09:00", which cannot be earlier than 9:00 by default|Yes|String|
| dailyEndDateTime|Available dialed end time, such as "20:00", which can be no later than 20:00 by default|Yes|String|
| robotCount|AI concurrency used by tasks|No|Int|
| jobPhoneNumberId|Line ID|Yes|Int|
| inactiveTimeList|Inactive time period, such as:[{"startTime":"12:00", "endTime":"13:00"}, {"startTime":"14:00", "endTime":"15:00"}, {"startTime":"16:00", "endTime":"17:00"}]|No|inactiveTimeDTOArrayList|
| inactiveDateList|Inactive dial date, such as:[{"startDate":"2022-02-05","endDate":"2022-02-07"}, {"startDate":"2022-02-08","endDate":"2022-02-09"}, {"startDate":"2022-02-10","endDate":"2022-02-11"}]|No|inactiveDateDTOArrayList |
| daysOfWeek|Days of Week, such as ["MONDAY","TUESDAY"]|No|Array|
| redial|Whether to redial|Yes|Boolean|
| redialCondition|Redial rules. This parameter is used to set automatic redial and specify automatic redial conditions. Only customers meeting this condition will perform automatic redial. Redial conditions can be divided into:( CALL_LOSS, "Call Loss Customer" ),( NO_ANSWER, "No Answer" ),( BUSY, "Busy Line" ),( REFUSED, "Rejected" ),( POWER_OFF, "Shutdown" ),( OUT_OF_SERVICE, "Shutdown" ),( CAN_NOT_CONNECT, "Cannot Connect" ),( FROM_PHONE_ERROR, "Caller Arrears" ),( SYSTEM_ERROR, "outbound call failed" ),( VACANT_NUMBER, "empty number" )For example: ["CALL_LOSS", "NO_ANSWER"]|No|Array|
| redialInterval|Redial interval, in minutes, the maximum value is 1440|No|Int|
| redialTimes|Redial times (1~3) interval|No|Int|



Request Parameters Description:  apiUrl
| parameters|Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  Created task ID| Long|


Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": 10912
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>




### Query Task Variable
>Description: Query task variable.

``` java
TaskBaseDTO queryVariableDTO = new TaskBaseDTO();
queryVariableDTO.setAppId("appId");
queryVariableDTO.setJobId(1L);
String result = aiVoiceSdkClient.queryTaskVariable(queryVariableDTO,apiUrl);
```
Request Parameters Description:  
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|
| jobId|Task Id|  Yes |Long|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|   Return Data| Array|


Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": [
        "Income",
        "The last four digit numbers of the certificates",
        "Relationship with self",
        "Purpose of loan",
        "name",
        "Job name",
        "Address of residence",
        "Certificate type",
        "Marital status"
    ]
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Import Customers to Task
>Description: Import Customers to Task.

``` java
ImportCustomerDTO importCustomerDTO = new ImportCustomerDTO();
importCustomerDTO.setAppId("appId");
importCustomerDTO.setJobId(1L);
importCustomerDTO.setCallRecordDup(true);
List<CustomerPersonDTO> customerPersonDTOList = new ArrayList<>();
CustomerPersonDTO customerPersonDTO = new CustomerPersonDTO();
customerPersonDTO.setName("name");
customerPersonDTO.setGender("gender");
Map propertiesMap = new HashMap<>();
propertiesMap.put("income","10");
propertiesMap.put("The last four digit numbers of the certificates","0235");
propertiesMap.put("Relationship with self","Friendship");
propertiesMap.put("Purpose of loan","buy a house");
propertiesMap.put("Job name","a");
propertiesMap.put("Address of residence","abc");
propertiesMap.put("Certificate type","123");
propertiesMap.put("Marital status","unmarried");
customerPersonDTO.setProperties(propertiesMap);
customerPersonDTOList.add(customerPersonDTO);
importCustomerDTO.setCustomerPersons(customerPersonDTOList);
String result = aiVoiceSdkClient.importCustomer(importCustomerDTO,apiUrl);
```
Request Parameters Description:  ImportCustomerDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|
| jobId|Task Id|  Yes |Long|
| callRecordDup|Whether the list has been called repeatedly default false|No|Boolean|
| customerPersons|Import the customer list. Up to 100 entries.|Yes|Array|
| name|Customer name|Yes|String|
| phoneNumber|Customer phone. if it is an encryption scenario, the encryption ID can be transmitted, and the length does not exceed 32 characters.Such as: 13000000001|Yes|String|| gender|Gender,MALE: male FEMALE: female, null value is passed, not null string|No|String|
| gender|Gender,MALE: male FEMALE: female, null value is passed, not null string|No|String|
| properties|User defined variables, you can add the caller's business information here, which will be completely returned during callback, This field is required if there are variables in scripts or SMS messages. It is not required and is invalid in other periods.Such as: { "Amount owed": "10.13", "Final repayment date": "October 3, 2018" }|  No|Map|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  Data that fails to be imported| Array|


Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": [
       "The customer already exists in this task,Phone Number:13000000001",
       "The customer already exists in this task,Phone Number:13000000001",
       "Customer custom property is incomplete,Phone Number:1300000000"
 ]
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>



### Open Task
>Description: Open Task

``` java
TaskBaseDTO taskBaseDTO = new TaskBaseDTO();
taskBaseDTO.setAppId("appId");
taskBaseDTO.setJobId(1L);
String result = aiVoiceSdkClient.taskStart(taskBaseDTO,apiUrl);
```
Request Parameters Description:  ImportCustomerDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|
| jobId|Task Id|  Yes |Long|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  Task ID| Long|


Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": 10912
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Modify AI Outbound Task
>Description: Modify AI outbound task.

``` java
OutboundTaskDTO outboundTaskDTO = new OutboundTaskDTO();
outboundTaskDTO.setAppId("appId");
outboundTaskDTO.setJobId(123L);
outboundTaskDTO.setName("name");
outboundTaskDTO.setDialogFlowId(1);
outboundTaskDTO.setStartDateTime("startDateTime");
outboundTaskDTO.setEndDateTime("endDateTime");
outboundTaskDTO.setDailyStartDateTime("dailyStartDateTime");
outboundTaskDTO.setDailyEndDateTime("dailyEndDateTime");
outboundTaskDTO.setRobotCount(1);
outboundTaskDTO.setJobPhoneNumberId(1);
List<InactiveTimeDTO> inactiveTimeDTOList = new ArrayList<>();
List<InactiveDateDTO> inactiveDateDTOList = new ArrayList<>();
InactiveTimeDTO inactiveTimeDTO = new InactiveTimeDTO();
inactiveTimeDTO.setStartTime("strTime");
inactiveTimeDTO.setEndTime("endTime");
inactiveTimeDTOList.add(inactiveTimeDTO);
InactiveDateDTO inactiveDateDTO = new InactiveDateDTO();
inactiveDateDTO.setStartDate("strDate");
inactiveDateDTO.setEndDate("endDate");
inactiveDateDTOList.add(inactiveDateDTO);
List<String> daysOfWeekList = new ArrayList<>();
daysOfWeekList.add("MONDAY");
daysOfWeekList.add("TUESDAY");
List<String> redialConditionList = new ArrayList<>();
redialConditionList.add("CALL_LOSS");
redialConditionList.add("NO_ANSWER");
outboundTaskDTO.setInactiveTimeList(inactiveTimeDTOList);
outboundTaskDTO.setInactiveDateList(inactiveDateDTOList);
outboundTaskDTO.setDaysOfWeek(daysOfWeekList);
outboundTaskDTO.setRedial(false);
outboundTaskDTO.setRedialCondition(redialConditionList);
outboundTaskDTO.setRedialInterval(1);
outboundTaskDTO.setRedialTimes(3);
String result = aiVoiceSdkClient.taskEdit(outboundTaskDTO,apiUrl);
```
Request Parameters Description:  OutboundTaskDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|
| name|Task name|Yes|String|
| jobId|Task ID|Yes|Long|
| dialogFlowId|Script ID|Yes|Int|
| mode|There are two ways to start a task. MANUAL is manual startup, which requires calling the startup task interface or manually starting a task on the interface. AUTO is automatic startup, which requires setting the task start time (startTime) to automatically start when creating a task.|Yes|String|
| startDateTime|Task auto-start date. This field is required only when the task start mode is AUTO. It is not required and is invalid at other time.For example, "2021-12-22 00:00:00".|No|String|
| endDateTime|Outbound call end time, such as "2022-02-07 10:00:00"|No|String|
| dailyStartDateTime|Available dialed start time, such as "09:00", which cannot be earlier than 9:00 by default|Yes|String|
| dailyEndDateTime|Available dialed end time, such as "20:00", which can be no later than 20:00 by default|Yes|String|
| robotCount|AI concurrency used by tasks|No|Int|
| jobPhoneNumberId|Line ID|Yes|Int|
| inactiveTimeList|Inactive time period, such as:[{"startTime":"12:00", "endTime":"13:00"}, {"startTime":"14:00", "endTime":"15:00"}, {"startTime":"16:00", "endTime":"17:00"}]|No|inactiveTimeDTOArrayList|
| inactiveDateList|Inactive dial date, such as:[{"startDate":"2022-02-05","endDate":"2022-02-07"}, {"startDate":"2022-02-08","endDate":"2022-02-09"}, {"startDate":"2022-02-10","endDate":"2022-02-11"}]|No|inactiveDateDTOArrayList |
| daysOfWeek|Days of Week, such as ["MONDAY","TUESDAY"]|No|Array|
| redial|Whether to redial|Yes|Boolean|
| redialCondition|Redial rules. This parameter is used to set automatic redial and specify automatic redial conditions. Only customers meeting this condition will perform automatic redial. Redial conditions can be divided into:( CALL_LOSS, "Call Loss Customer" ),( NO_ANSWER, "No Answer" ),( BUSY, "Busy Line" ),( REFUSED, "Rejected" ),( POWER_OFF, "Shutdown" ),( OUT_OF_SERVICE, "Shutdown" ),( CAN_NOT_CONNECT, "Cannot Connect" ),( FROM_PHONE_ERROR, "Caller Arrears" ),( SYSTEM_ERROR, "outbound call failed" ),( VACANT_NUMBER, "empty number" )For example: ["CALL_LOSS", "NO_ANSWER"]|No|Array|
| redialInterval|Redial interval, in minutes, the maximum value is 1440|No|Int|
| redialTimes|Redial times (1~3) interval|No|Int|



Request Parameters Description:  apiUrl
| parameters|Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  Task id| Long|


Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": 10912
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Pause Task
>Description: Pause task.

``` java
TaskBaseDTO taskBaseDTO = new TaskBaseDTO();
taskBaseDTO.setAppId("appId");
taskBaseDTO.setJobId(1L);
String result = aiVoiceSdkClient.taskStop(taskBaseDTO,apiUrl);
```
Request Parameters Description:  TaskBaseDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|
| jobId|Task Id|  Yes |Long|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  null| null|


Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": null
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Pause Task
>Description: Pause task.

``` java
TaskBaseDTO taskBaseDTO = new TaskBaseDTO();
taskBaseDTO.setAppId("appId");
taskBaseDTO.setJobId(1L);
String result = aiVoiceSdkClient.taskDel(taskBaseDTO,apiUrl);
```
Request Parameters Description:  TaskBaseDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|
| jobId|Task Id|  Yes |Long|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  null| null|


Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": null
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Query Task List
>Description: Query Task List

``` java
TaskQueryDTO taskQueryDTO = new TaskQueryDTO();
taskQueryDTO.setCurrent(1);
taskQueryDTO.setSize(15);
Map params = new HashMap<>();
params.put("appId","appId");
params.put("name","name");
taskQueryDTO.setParams(params);
String result = aiVoiceSdkClient.taskList(taskQueryDTO,apiUrl);
```
Request Parameters Description:  TaskQueryDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| current|Current page, 1-N|  Yes |Int|
| size|Number of displays per page, 1-100|  Yes |Int|
| params|Query parameters|  Yes|Object|
| &nbsp;&nbsp;appId|Application id|  Yes |String|
| &nbsp;&nbsp;name|Task name|  No |String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  Return Data| Object|
| &nbsp;&nbsp;total|  Total number| Long|
| &nbsp;&nbsp;size|  Number of items displayed per page| Int|
| &nbsp;&nbsp;current|  Current Page| Int|
| &nbsp;&nbsp;pages|  Total Pages| Int|
| &nbsp;&nbsp;records| Record| Array|
| &nbsp;&nbsp;&nbsp;&nbsp;jobId| Task id| Long|
| &nbsp;&nbsp;&nbsp;&nbsp;name| Task name| String|
| &nbsp;&nbsp;&nbsp;&nbsp;dialogFlowName| Script name| String|
| &nbsp;&nbsp;&nbsp;&nbsp;robotCount| AI concurrency used by tasks| Int|
| &nbsp;&nbsp;&nbsp;&nbsp;mode| Task startup mode (MANUAL, AUTO)| String|
| &nbsp;&nbsp;&nbsp;&nbsp;hangupSms| Whether to enable SMS on hook| Boolean|
| &nbsp;&nbsp;&nbsp;&nbsp;taskTotal| Total number of calls| Int|
| &nbsp;&nbsp;&nbsp;&nbsp;taskCompleted| Number of successful calls| Int|
| &nbsp;&nbsp;&nbsp;&nbsp;status| Task status| String|
| &nbsp;&nbsp;&nbsp;&nbsp;isDialogFlowUnbind| Whether the script is untied| String|
| &nbsp;&nbsp;&nbsp;&nbsp;createTime| Create time| String|



Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "records": [
            {
                "jobId": 20,
                "name": "lilin_name_8",
                "dialogFlowName": "Credit audit - information confirmation - new version 8.12",
                "jobPhoneNumberName": "Skyline's own line-63",
                "robotCount": 1,
                "mode": "AUTO",
                "hangupSms": false,
                "taskTotal": 0,
                "taskCompleted": 0,
                "status": "NOT_STARTED",
                "isDialogFlowUnbind": false,
                "createTime": "2022-09-20 16:57:04"
            }
        ],
        "total": 1,
        "size": 25,
        "current": 1,
        "pages": 1
    }
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Get the Unfinished Task Phone Number
>Description: Get the Unfinished Task Phone Number.

``` java
TaskQueryDTO taskQueryDTO = new TaskQueryDTO();
taskQueryDTO.setCurrent(1);
taskQueryDTO.setSize(15);
Map params = new HashMap<>();
params.put("appId","appId");
params.put("taskStatus","CAN_NOT_START");
taskQueryDTO.setParams(params);
String result = aiVoiceSdkClient.taskNoCall(taskQueryDTO);
```
Request Parameters Description:  TaskQueryDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| current|Current page, 1-N|  Yes |Int|
| size|Number of displays per page, 1-100|  Yes |Int|
| params|Query parameters|  Yes|Object|
| &nbsp;&nbsp;appId|Application id|  Yes |String|
| &nbsp;&nbsp;taskStatus|Task status: CAN_NOT_START(task can not start), CAN_START(task can start), IN_PROCESS(task is starting)|  No |String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  Return Data| Object|
| &nbsp;&nbsp;total|  Total number| Long|
| &nbsp;&nbsp;size|  Number of items displayed per page| Int|
| &nbsp;&nbsp;current|  Current Page| Int|
| &nbsp;&nbsp;pages|  Total Pages| Int|
| &nbsp;&nbsp;records| Record| Array|
| &nbsp;&nbsp;&nbsp;&nbsp;jobId| Task id| Long|
| &nbsp;&nbsp;&nbsp;&nbsp;customerPersonId|Customers Id| String|
| &nbsp;&nbsp;&nbsp;&nbsp;customerPersonName|Customer name| String|
| &nbsp;&nbsp;&nbsp;&nbsp;calledPhoneNumber|Customer phone| String|
| &nbsp;&nbsp;&nbsp;&nbsp;status| Task status: CAN_NOT_START(task can not start), CAN_START(task can start), IN_PROCESS(task is starting)| String|
| &nbsp;&nbsp;&nbsp;&nbsp;properties| User defined variables|Map|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "records": [
            {
                "jobId": 71000,
                "customerPersonId": 14476003,
                "calledPhoneNumber": "18188888888",
                "customerPersonName": "1231",
                "status": "NOT_STARTED",
                "properties": {
                    "customerRecordId": "2212151548232000003",
                    "name": "1",
                    "Relationship with self": "1",
                    "Address of residence": "1",
                    "Purpose of loan": "1",
                    "Marital status": "1",
                    "Job name": "11",
                    "Income": "100000",
                    "The last four digit numbers of the certificates": "1111",
                    "Certificate type": "11"
                }
            }
        ],
        "total": 1,
        "size": 20,
        "current": 1,
        "searchCount": true,
        "pages": 1
    }
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Delete Uncalled Numbers From a Task
>Description: Delete Uncalled Numbers From a Task

``` java
UncalledNumberDTO uncalledNumberDTO = new UncalledNumberDTO();
uncalledNumberDTO.setAppId("appId");
uncalledNumberDTO.setJobId(1L);
uncalledNumberDTO.setName("name");
List<NumberDTO> numberDTOList = new ArrayList<>();
NumberDTO numberDTO = new NumberDTO();
numberDTO.setPhoneNumber("12345678911");
numberDTO.setName("test");
numberDTOList.add(numberDTO);
uncalledNumberDTO.setJobPhoneNumberList(numberDTOList);
String result = aiVoiceSdkClient.delUncalledNumbers(uncalledNumberDTO,apiUrl);
```
Request Parameters Description:  UncalledNumberDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id|  Yes |String|
| jobId|Task Id|  Yes |String|
| name|Task name|  No|String|
| jobPhoneNumberList|Data set|  Yes|List|
| &nbsp;&nbsp;phoneNumber|Phone name|  Yes |String|
| &nbsp;&nbsp;name|Name|  No |String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  Number of successes| Long|



Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": 10
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Query Call Records in Time Period
>Description: Query Call Records in Time Period

``` java
TaskQueryDTO taskQueryDTO = new TaskQueryDTO();
taskQueryDTO.setCurrent(1);
taskQueryDTO.setSize(15);
Map params = new HashMap<>();
params.put("appId","appId");
params.put("startTime","startTime");
params.put("endTime","endTime");
taskQueryDTO.setParams(params);
String result = aiVoiceSdkClient.recordQuery(taskQueryDTO,apiUrl);
```
Request Parameters Description:  TaskQueryDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| current|Current page, 1-N|  Yes |Int|
| size|Number of displays per page, 1-100|  Yes |Int|
| params|Query parameters|  Yes|Object|
| &nbsp;&nbsp;appId|Application id|  Yes |String|
| &nbsp;&nbsp;startTime|Query start time, ISO8601 standard time format: 2022-01-01T00:00:00+08:00|  Yes |String|
| &nbsp;&nbsp;endTime|Query start time, ISO8601 standard time format: 2022-01-31T00:00:00+08:00|  Yes |String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status|"0"means successful, others than 0 means failure, seeing  [Status code description](https://www.onbuka.com/sms-api1/#s3) description|  String   |
| reason|   Failure reason description |  String|
| data|  Return Data| Object|
| &nbsp;&nbsp;total|  Total number| Long|
| &nbsp;&nbsp;size|  Number of items displayed per page| Int|
| &nbsp;&nbsp;current|  Current Page| Int|
| &nbsp;&nbsp;pages|  Total Pages| Int|
| &nbsp;&nbsp;records| Record| Array|
| &nbsp;&nbsp;&nbsp;&nbsp;keyId| ID| String|
| &nbsp;&nbsp;&nbsp;&nbsp;appId| Application id| String|
| &nbsp;&nbsp;&nbsp;&nbsp;callId|Unique Call ID (internal)| String|
| &nbsp;&nbsp;&nbsp;&nbsp;callRecordId|Unique Call ID (third party)| String|
| &nbsp;&nbsp;&nbsp;&nbsp;robotCount| AI concurrency used by tasks| Int|
| &nbsp;&nbsp;&nbsp;&nbsp;callJobId| Task ID| String|
| &nbsp;&nbsp;&nbsp;&nbsp;dialogFlowId| Script ID| String|
| &nbsp;&nbsp;&nbsp;&nbsp;tenantPhoneNumberId| Line ID|String|
| &nbsp;&nbsp;&nbsp;&nbsp;calledPhoneNumber| Customer phone number| String|
| &nbsp;&nbsp;&nbsp;&nbsp;hangupBy| Hangup status| String|
| &nbsp;&nbsp;&nbsp;&nbsp;customerPersonName| Customer name| String|
| &nbsp;&nbsp;&nbsp;&nbsp;analysisBasis| Intention analysis basis| String|
| &nbsp;&nbsp;&nbsp;&nbsp;resultStatus| Call results| String|
| &nbsp;&nbsp;&nbsp;&nbsp;startTime| Call start time| String|
| &nbsp;&nbsp;&nbsp;&nbsp;endTime| Call end time| String|
| &nbsp;&nbsp;&nbsp;&nbsp;chatDuration| Call duration (unit: second)| String|
| &nbsp;&nbsp;&nbsp;&nbsp;chargedDuration| Billing duration (unit: second)| String|
| &nbsp;&nbsp;&nbsp;&nbsp;chatRound| Chat round| String|
| &nbsp;&nbsp;&nbsp;&nbsp;attributes| User attribute| String|
| &nbsp;&nbsp;&nbsp;&nbsp;customerConcern| User concerns| String|
| &nbsp;&nbsp;&nbsp;&nbsp;properties| Custom variables| String|
| &nbsp;&nbsp;&nbsp;&nbsp;intentLevelDetailName| Intention tag name| String|
| &nbsp;&nbsp;&nbsp;&nbsp;fullAudioUrl| User and AI composite recording| String|
| &nbsp;&nbsp;&nbsp;&nbsp;customerAudioUrl| User Recording| String|
| &nbsp;&nbsp;&nbsp;&nbsp;dynamicProperties| Dynamic variables during call| String|
| &nbsp;&nbsp;&nbsp;&nbsp;redialTimes| Number of automatic Redials| String|





Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "records": [
            {
                "keyId": "63340c952e896c2d1c773b2f",
                "appId": "lTWfdrEp",
                "callId": "2209281656562000005",
                "callRecordId": "219354",
                "callJobId": "11142",
                "dialogFlowId": "8682",
                "tenantPhoneNumberId": "2958",
                "customerPersonName": "lii",
                "calledPhoneNumber": "86111111111111",
                "hangupBy": "INITIAL_HANGUP",
                "resultStatus": "ANSWERED",
                "startTime": "2022-09-28 16:57:11",
                "endTime": "2022-09-28 16:57:50",
                "chatDuration": "32",
                "chargedDuration": "60",
                "chatRound": "4",
                "attributes": "[]",
                "customerConcern": "[]",
                "analysisBasis": "Hit node: contact with the borrower, and this node has set the intention level to: F(Applicant touchable)",
                "properties": "{Relationship with self=21, name=21}",
                "intentLevelDetailName": "F(Applicant touchable)",
                "fullAudioUrl": "https://obs-ai-call-engine.obs.ap-southeast-3.myhuaweicloud.com:443/DialogueRecording/TenantId2038/CallJobId11142/Yfgx_JId_11142_SId_-1_TId_19991133/ai_user.wav",
                "customerAudioUrl": "https://obs-ai-call-engine.obs.ap-southeast-3.myhuaweicloud.com:443/DialogueRecording/TenantId2038/CallJobId11142/Yfgx_JId_11142_SId_-1_TId_19991133/user.wav",
                "dynamicProperties": "{Whether there is contact with the borrower=contact with the borrower, Relationship with self=21, phone=18186441005, sex=Female, Whether the relationship with me is true=the relationship with me is not true, name=446}",
                "redialTimes": "0"
            }
        ],
        "total": 1,
        "size": 20,
        "current": 1,
        "pages": 1
    }
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>
