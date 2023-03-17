[TOC]
## VOICE-SDK

> USER-SDK voice-related functional modules
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("key","secret");
VoiceSdkClient voiceSdkClient = VoiceSdkClient.getInstance(apiData);
```
### Create Phone
>Description: Create phones by batch.
``` java
SipDTO sipDTO = new SipDTO();
sipDTO.setAppId("appId");
sipDTO.setPhoneName("sip");
sipDTO.setQuantity(1);
sipDTO.setDisplayNum("7777777");
sipDTO.setGroupName("sipGroup");
String result =  voiceSdkClient.sipAdd(sipDTO,apiUrl);
```
Request Parameters Description:  SipDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Audio application ID| Yes|String|
| groupName|Name of phone group: 4-32 characters,no repetition is allowed under the same application. |  Yes|String|
| phoneName| Phone name: 4-32 characters, no repetition is allowed under the same application.|  Yes|String|
| quantity| Number of phones, interval: 1-50 |  Yes|Int|
| displayNum|Display number, 7-13 digits | Yes|String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data|    By this method, it will return to null. | String |



Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": null
}
```
<span style="float:right">[**TOP**](#VOICE-SDK)</span>
<br/>

### Inquire Phone
>Description: Inquire phones created under a designated audio application.

``` java
QueryDTO sipQueryDTO = new QueryDTO();
Map params = new HashMap<>();
params.put("appId","appId");
sipQueryDTO.setParams(params);
sipQueryDTO.setCurrent(1);
sipQueryDTO.setSize(1);
String result =  voiceSdkClient.sipQuery(sipQueryDTO,apiUrl);
```
Request Parameters Description:  QueryDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| current|Current page number: 1-N| Yes|Int|
| size|Number displayed on each page: 1-100|  Yes|Int|
| params| Parameters on each page|  Yes|Map|
| &nbsp;&nbsp;appId| Audio application ID |  Yes|String|



Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Data on each page | JSONObject|
| &nbsp;&nbsp;total|Total record number | Int|
| &nbsp;&nbsp;size|Number displayed on each page| Int|
| &nbsp;&nbsp;current|Current page number| Int|
| &nbsp;&nbsp;pages|Total pages | Int|
| &nbsp;&nbsp;records|Data set | JSONArray|
| &nbsp;&nbsp;&nbsp;&nbsp;groupName|Name of phone group|String|
| &nbsp;&nbsp;&nbsp;&nbsp;phoneName|Phone name|String|
| &nbsp;&nbsp;&nbsp;&nbsp;account|Phone account| String|
| &nbsp;&nbsp;&nbsp;&nbsp;password|Phone password | String|
| &nbsp;&nbsp;&nbsp;&nbsp;displayNum|Phone display number| String|

Response Sample：
``` json
{
  "status": "0",
  "reason":" success",
  "data": {
    "total": 5,
    "size": 20,
    "current": 1,
    "pages": 1,
    "records":[
      {
        "groupName":"sipGroup",
        "phoneName":"sip-1",
        "account":"test_001",
        "password":"LX9FZdF2",
        "displayNum":"861000000"
      }
    ]
  }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Reset Phone Password
>Description: Reset the phone password of the designated phone account, and return to the new phone password.

``` java
SipResetDTO sipResetDTO = new SipResetDTO();
sipResetDTO.setAppId("appId");
sipResetDTO.setAccount("account");
String result =  voiceSdkClient.sipReset(sipResetDTO,apiUrl);
```
Request Parameters Description:  SipResetDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| account|Phone account: 4-32 characters| Yes|String|
| appId| Audio application ID |  Yes|String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Resetting information | JSONObject|
| &nbsp;&nbsp;account|Phone account| String|
| &nbsp;&nbsp;password|New phone password| String|


Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": {
    "account": "test_001",
    "password": "Zi6CsOka"
  }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Upload Audio File
>Description: The user can upload an audio file via this API. For sending audio group call, the audio file ID can be used for launching a group call. It supports uploading of files of .mp3 or .wav format.

``` java
FileUploadDTO fileUploadDTO = new FileUploadDTO();
fileUploadDTO.setFileName("fineName");
fileUploadDTO.setFile("file");
String result =  voiceSdkClient.fileUpload(fileUploadDTO,apiUrl);
```
Request Parameters Description:  FileUploadDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| fileName|File name with suffix, 5-32 characters. Repetition of names is not allowed.| Yes|String|
| file| File contents of base64 code (For base64 code conversion, please refer to the JAVA sample code at the very bottom of the program.) |  Yes|String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Audio file ID | String|

Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": "1202202254d4c6372d6f341e999c7ecd0683ee464.mp3"
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Inquire Audio File
>Description: Inquire uploaded audio files.

``` java
QueryDTO queryDTO = new QueryDTO();
queryDTO.setCurrent(1);
queryDTO.setSize(10);
String result = voiceSdkClient.fileQuery(queryDTO,apiUrl);
```
Request Parameters Description:  QueryDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| current|Current page number: 1-N| Yes|Int|
| size| Number displayed on each page: 1-100 |Yes|Int|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Data on each page | JSONObject|
| &nbsp;&nbsp;total|Total record number | Int|
| &nbsp;&nbsp;size|Number displayed on each page| Int|
| &nbsp;&nbsp;current|Current page number| Int|
| &nbsp;&nbsp;pages|Total pages | Int|
| &nbsp;&nbsp;records|Data set | JSONArray|
| &nbsp;&nbsp;&nbsp;&nbsp;fileId|Audio file ID|String|
| &nbsp;&nbsp;&nbsp;&nbsp;fileName|Audio file name|String|


Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": {
    "total" :5,
    "size": 20,
    "current": 1,
    "pages": 1,
    "records": [
      {
        "fileId": "1202202254d4c6372d6f341e999c7ecd0683ee464.mp3",
        "fileName": "test.mp3"
      }
    ]
  }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Send Audio Group Call
>Description: Launch an audio group call via uploaded audio file ID.

``` java
SendGroupDTO sendGroupDTO = new SendGroupDTO();
sendGroupDTO.setCallee("callee");
sendGroupDTO.setDisplayNum("displayNum");
sendGroupDTO.setFileId("fileId");
sendGroupDTO.setAppId("appId");
sendGroupDTO.setMaxDuration(12313155);
sendGroupDTO.setLoopCount(1);
String result =  voiceSdkClient.sendGroup(sendGroupDTO,apiUrl);
```
Request Parameters Description:  SendGroupDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| callee|Called number: up to 200 mobile phone numbers. Different mobile phone numbers should be separated by a comma. Each mobile phone number: 7-15 digits composed of national code + mobile phone number.| Yes|String|
| displayNum|Display number: 7-15 digits or null.| Yes|String|
| fileId|Uploaded audio file ID| Yes|String|
| appId|Audio application ID| Yes|String|
| maxDuration|Maximum call duration: It will be forced to hang up N seconds after being put through. 1-120 digits or null.| No|Int|
| loopCount| Time of loop count: 1-3, by default: 1. Null is allowed. |No|Int|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Submitting result set | JSONArray|
| &nbsp;&nbsp;voiceId|Exclusive recording ID| String|
| &nbsp;&nbsp;callee|Called number| String|
| &nbsp;&nbsp;terminationCode|Submission status: 0 for success, and all others for failure.| String|
| &nbsp;&nbsp;terminationReason|Status description| String|



Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": [
    {
      "voiceId": "2203031134011000001",
      "callee": "932111111111",
      "terminationCode": "0",
      "terminationReason": "success"
    },
    {
      "voiceId": "2203031134011000002",
      "callee": "932111111112",
      "terminationCode": "0",
      "terminationReason": "success"
    }
  ]
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Send Audio Verification Code
>Description: Send audio verification code via designated language and designated language text.

``` java
SendCodeDTO sendCodeDTO = new SendCodeDTO();
sendCodeDTO.setCallee("callee");
sendCodeDTO.setDisplayNum("displayNum");
sendCodeDTO.setAppId("appId");
sendCodeDTO.setLanguage("EN");
sendCodeDTO.setText("text");
sendCodeDTO.setLoopCount(1);
String result =  voiceSdkClient.sendCode(sendCodeDTO,apiUrl);
```
Request Parameters Description:  SendCodeDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| callee|Called number: 7-15 digits composed of national code + mobile phone number.| Yes|String|
| displayNum|Display number: 7-15 digits or null.| No|String|
| language|Language code[ Vietnamese: VN,English: EN,Japanese: JP, Arabic: ARB, German: DE,Hindi: IN,Italian: IT,Korean: KR,Russian: RU, Spanish: ES,Portuguese: PT,Indonesian: IDN,Bangladesh: BD]| Yes|String|
| text|The text contents should correspond to the language code(COMMA required between each verification code)| Yes|String|
| appId|Audio application ID.| Yes|String|
| loopCount| Time of loop count: 1-3, by default: 1. Null is allowed. |Yes|Int|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Exclusive recording ID | String|




Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": "2203031113381000002"
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>



### Invoke Phone
>Description: The API is for invoking phone for a call.

``` java
SendSipDTO sendSipDTO = new SendSipDTO();
sendSipDTO.setAppId("appId");
sendSipDTO.setAccount("account");
sendSipDTO.setCallee("callee");
sendSipDTO.setDisplayNum("1234567");
String result =  voiceSdkClient.sendSip(sendSipDTO,apiUrl);
```
Request Parameters Description:  SendSipDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| callee|Called number: 7-15 digits composed of national code + mobile phone number.| Yes|String|
| displayNum|Display number: 7-15 digits or null.| No|String|
| account|Phone account| Yes|String|
| appId|Audio application ID.| Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|

Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Exclusive recording ID | String|

Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": "2203031113381000002"
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>



### Inquire Single Phone Record
>Description: Inquire the record information of a designated phone (for recent two months).
``` java
String voiceId = "voiceId";
String result =  voiceSdkClient.recordSip(voiceId,apiUrl);
```
Request Parameters Description:  
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| voiceId|Exclusive recording ID| Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|

Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Record detail | JSONObject|
| &nbsp;&nbsp;voiceId| Exclusive recording ID| String|
| &nbsp;&nbsp;sipGroupName| Name of phone group| String|
| &nbsp;&nbsp;phoneName| Phone name| String|
| &nbsp;&nbsp;callee| Called number| String|
| &nbsp;&nbsp;displayNum| Display number| String|
| &nbsp;&nbsp;code| Regional operator| String|
| &nbsp;&nbsp;submitTime| Submitting time| String|
| &nbsp;&nbsp;callTime| Calling time| String|
| &nbsp;&nbsp;ringingTime| Ringing time| String|
| &nbsp;&nbsp;answerTime| Answering time| String|
| &nbsp;&nbsp;hangupTime| Hanging-up time| String|
| &nbsp;&nbsp;callDuration| Call duration (second)| Int|
| &nbsp;&nbsp;chargedDuration| Charged duration (second)| Int|
| &nbsp;&nbsp;terminationCode| Status code| String|
| &nbsp;&nbsp;terminationReason| Status code description| String|
| &nbsp;&nbsp;costEur| Consumption amount (€)| String|
| &nbsp;&nbsp;billPeriod| Billing period: 20+20, 60+60| String|
| &nbsp;&nbsp;rate| Rate (€)| String|
| &nbsp;&nbsp;recordingFileId| Exclusive ID of recording file| String|

Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data":{
    "voiceId": "2203031113381000002",
    "sipGroupName": "group1",
    "phoneName": "sipName8555",
    "callee": "8613500000000",
    "displayNum": "1008122211",
    "code": "Afghanistan(Kandahar)",
    "submitTime": "2022-02-18T14:42:40+08:00",
    "callTime": "2022-02-18T14:42:45+08:00",
    "ringingTime": "2022-02-18T14:42:47+08:00",
    "answerTime": "2022-02-18T14:42:50+08:00",
    "hangupTime": "2022-02-18T14:42:55+08:00",
    "callDuration": 5,
    "chargedDuration": 5,
    "terminationCode": "1000",
    "terminationReason": "success",
    "costEur": "2",
    "billPeriod": "20+20",
    "rate": "1.2",
    "recordingFileId": "3e2f0781-9642-40ec-8bbe-df35abec72d4"
  }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Inquire Phone Records By Batch
>Description: Inquire phone records by batch on a page basis (for recent two months. The maximum interval between the starting time and the ending time is 31 days).

``` java
QueryDTO queryDTO = new QueryDTO();
queryDTO.setCurrent(1);
queryDTO.setSize(1);
Map params = new HashMap<>();
params.put("strTime","startTime");
params.put("endTime","endTime");
params.put("groupName","groupName");
params.put("phoneName","phoneName");
queryDTO.setParams(params);
String result =  voiceSdkClient.recordSipQuery(queryDTO,apiUrl);
```
Request Parameters Description:  QueryDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| current|Current page number: 1-N| Yes|Int|
| size| Number displayed on each page: 1-100 |Yes|Int|
| params| Parameters on each page |Yes|Map|
| &nbsp;&nbsp;strTime| Starting time of inquiry: ISO8601 standard time format 2022-01-01T00:00:00+08:00|Yes|String|
| &nbsp;&nbsp;endTime| Ending time of inquiry: ISO8601 standard time format 2022-01-31T00:00:00+08:00|Yes|String|
| &nbsp;&nbsp;sipGroupName| Name of phone group, exact match|No|String|
| &nbsp;&nbsp;phoneName| Phone name, exact match|No|String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Data on each page | JSONObject|
| &nbsp;&nbsp;total| Total record number| Int|
| &nbsp;&nbsp;size|Number displayed on each page| Int|
| &nbsp;&nbsp;current|Current page number| Int|
| &nbsp;&nbsp;pages| Total pages| Int|
| &nbsp;&nbsp;searchCount|Inquiry status| Boolean|
| &nbsp;&nbsp;records| Data set| JSONArray|
|  &nbsp;&nbsp;&nbsp;&nbsp;voiceId| Exclusive recording ID| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;sipGroupName| Name of phone group| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;phoneName| Phone name| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;callee| Called number| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;displayNum| Display number| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;code| Regional operator| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;submitTime| Submitting time| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;callTime| Calling time| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;ringingTime| Ringing time| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;answerTime| Answering time| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;hangupTime| Hanging-up time| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;callDuration| Call duration(second)|Int|
|  &nbsp;&nbsp;&nbsp;&nbsp;chargedDuration| Charged duration (second)| Int|
|  &nbsp;&nbsp;&nbsp;&nbsp;terminationCode| Status code| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;terminationReason| Status code description| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;costEur| Consumption amount (€)| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;billPeriod| Billing period: 20+20, 60+60| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;rate| Rate (€)| String|
|  &nbsp;&nbsp;&nbsp;&nbsp;recordingFileId| Exclusive ID of recording file| String|

Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": {
    "total": 5,
    "size": 20,
    "current": 1,
    "pages": 1,
    "searchCount": true,
    "records": [
      {
        "voiceId": "2203031113381000002",
        "sipGroupName": "group1",
        "phoneName": "sipName8555",
        "callee": "8613500000000",
        "displayNum": "1008122211",
        "code": "Afghanistan(Kandahar)",
        "submitTime": "2022-02-18T14:42:40+08:00",
        "callTime": "2022-02-18T14:45:42+08:00",
        "ringingTime": "2022-02-18T14:42:47+08:00",
        "answerTime": "2022-02-18T14:42:50+08:00",
        "hangupTime": "2022-02-18T14:42:55+08:00",
        "callDuration": 5,
        "chargedDuration": 5,
        "terminationCode": "1000",
        "terminationReason": "success",
        "costEur": "2",
        "billPeriod": "20+20",
        "rate": "1.2",
        "recordingFileId": "12022022570cc2484c59d4f8b9745d34226285b1e.mp3"
      }
    ]
  }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Inquire Single Group Call or Verification Code Record
>Description: Inquire the recording information of a designated group call or verification code (for recent two months).

``` java
String voiceId = "voiceId";
String result = voiceSdkClient.recordGroup(queryDTO,apiUrl);
```
Request Parameters Description:  
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| voiceId|Exclusive recording ID| Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|

Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Record detail | JSONObject|
| &nbsp;&nbsp;voiceId| Exclusive recording ID| String|
| &nbsp;&nbsp;callee| Called number| String|
| &nbsp;&nbsp;displayNum| Display number| String|
| &nbsp;&nbsp;code| Regional operator| String|
| &nbsp;&nbsp;submitTime| Submitting time| String|
| &nbsp;&nbsp;callTime| Calling time| String|
| &nbsp;&nbsp;ringingTime| Ringing time| String|
| &nbsp;&nbsp;answerTime| Answering time| String|
| &nbsp;&nbsp;hangupTime| Hanging-up time| String|
| &nbsp;&nbsp;callDuration| Call duration (second)| Int|
| &nbsp;&nbsp;chargedDuration| Charged duration (second)| Int|
| &nbsp;&nbsp;terminationCode| Status code| String|
| &nbsp;&nbsp;terminationReason| Status code description| String|
| &nbsp;&nbsp;costEur| Consumption amount (€)| String|
| &nbsp;&nbsp;billPeriod| Billing period: 20+20, 60+60| String|
| &nbsp;&nbsp;rate| Rate (€)| String|
| &nbsp;&nbsp;baseCost|Basic Cost (€)| String|
| &nbsp;&nbsp;voiceFileId|Exclusive ID of recording file| String|
| &nbsp;&nbsp;feedbackValue|Button feedback (-1: nothing, no; -1: button)| String|


Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data":{
    "voiceId": "2203031113381000002",
    "callee": "8613500000000",
    "displayNum": "1008122211",
    "code": "Afghanistan(Kandahar)",
    "submitTime": "2022-02-18T14:42:40+08:00",
    "callTime": "2022-02-18T14:42:45+08:00",
    "ringingTime": "2022-02-18T14:42:47+08:00",
    "answerTime": "2022-02-18T14:42:50+08:00",
    "hangupTime": "2022-02-18T14:42:55+08:00",
    "callDuration": 5,
    "chargedDuration": 5,
    "terminationCode": "1000",
    "terminationReason": "success",
    "costEur": "2",
    "billPeriod": "20+20",
    "rate": "1.2",
    "baseCost": "1",
    "voiceFileId": "12022022570cc2484c59d4f8b9745d34226285b1e.mp3",
    "feedbackValue": "1"
  }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Inquire Group Call or Verification Code Records by Batch
>Description: Inquire the recording information of a group call or verification code by batch on a page basis (for recent two months. The maximum interval between the starting time and the ending time is 31 days).
``` java
QueryDTO queryDTO = new QueryDTO();
queryDTO.setCurrent(1);
queryDTO.setSize(1);
Map params = new HashMap<>();
params.put("strTime","strTime");
params.put("endTime","endTime");
queryDTO.setParams(params);
String result =  voiceSdkClient.recordGroupQuery(queryDTO,apiUrl);
```
Request Parameters Description:  QueryDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| current|Current page number: 1-N| Yes|Int|
| size| Number displayed on each page: 1-100 |Yes|Int|
| params| Parameters on each page |Yes|Map|
| &nbsp;&nbsp;strTime| Starting time of inquiry: ISO8601 standard time format 2022-01-01T00:00:00+08:00|Yes|String|
| &nbsp;&nbsp;endTime| Ending time of inquiry: ISO8601 standard time format 2022-01-31T00:00:00+08:00|Yes|String|
| &nbsp;&nbsp;sipGroupName| Name of phone group, exact match|No|String|
| &nbsp;&nbsp;phoneName| Phone name, exact match|No|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|

Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data| Data on each page | JSONObject|
| &nbsp;&nbsp;total| Total record number| Int|
| &nbsp;&nbsp;size|Number displayed on each page| Int|
| &nbsp;&nbsp;current|Current page number| Int|
| &nbsp;&nbsp;pages| Total pages| Int|
| &nbsp;&nbsp;searchCount|Inquiry status| Boolean|
| &nbsp;&nbsp;records| Data set| JSONArray|
|&nbsp;&nbsp;&nbsp;&nbsp;voiceId| Exclusive recording ID| String|
| &nbsp;&nbsp;&nbsp;&nbsp;callee| Called number| String|
| &nbsp;&nbsp;&nbsp;&nbsp;displayNum| Display number| String|
| &nbsp;&nbsp;&nbsp;&nbsp;code| Regional operator| String|
| &nbsp;&nbsp;&nbsp;&nbsp;submitTime| Submitting time| String|
| &nbsp;&nbsp;&nbsp;&nbsp;callTime| Calling time| String|
| &nbsp;&nbsp;&nbsp;&nbsp;ringingTime| Ringing time| String|
| &nbsp;&nbsp;&nbsp;&nbsp;answerTime| Answering time| String|
| &nbsp;&nbsp;&nbsp;&nbsp;hangupTime| Hanging-up time| String|
| &nbsp;&nbsp;&nbsp;&nbsp;callDuration| Call duration (second)| Int|
| &nbsp;&nbsp;&nbsp;&nbsp;chargedDuration| Charged duration (second)| Int|
| &nbsp;&nbsp;&nbsp;&nbsp;terminationCode| Status code| String|
| &nbsp;&nbsp;&nbsp;&nbsp;terminationReason| Status code description| String|
| &nbsp;&nbsp;&nbsp;&nbsp;costEur| Consumption amount (€)| String|
| &nbsp;&nbsp;&nbsp;&nbsp;billPeriod| Billing period: 20+20, 60+60| String|
| &nbsp;&nbsp;&nbsp;&nbsp;rate| Rate (€)| String|
| &nbsp;&nbsp;&nbsp;&nbsp;baseCost|Basic Cost (€)| String|
| &nbsp;&nbsp;&nbsp;&nbsp;voiceFileId|Exclusive ID of recording file| String|
| &nbsp;&nbsp;&nbsp;&nbsp;feedbackValue|Button feedback (-1: nothing, no; -1: button)| String|

Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": {
    "total": 5,
    "size": 20,
    "current": 1,
    "pages": 1,
    "searchCount": true,
    "records": [
      {
        "voiceId": "2203031113381000002",
        "callee": "8613500000000",
        "displayNum": "1008122211",
        "code": "Afghanistan(Kandahar)",
        "submitTime": "2022-02-18T14:42:40+08:00",
        "callTime": "2022-02-18T14:45:42+08:00",
        "ringingTime": "2022-02-18T14:42:47+08:00",
        "answerTime": "2022-02-18T14:42:50+08:00",
        "hangupTime": "2022-02-18T14:42:55+08:00",
        "callDuration": 5,
        "chargedDuration": 5,
        "terminationCode": "1000",
        "terminationReason": "success",
        "costEur": "2",
        "billPeriod": "20+20",
        "rate": "1.2",
        "baseCost": "1",
        "voiceFileId": "12022022570cc2484c59d4f8b9745d34226285b1e.mp3",
        "feedbackValue": "1"
      }
    ]
  }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>

-----------------------