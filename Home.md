# BUKA-JAVA-SDK INSTRUCTIONS FOR USE
**BUKA-JAVA-SDK** Integrate APIs in many Skyline products to facilitate customer connection. Currently the SDK includes the following modules
- **ACCOUNT-SDK**  : user information-related functional modules
- **SMS-SDK** : sms-related functional modules
- **VOICE-SDK** : voice-related functional modules
- **EMAIL-SDK** : mail-related functional modules
- **OTP-SDK** : opt-related functional modules
- **AIVOICE-SDK**: ai voice-related functional modules

>Acquisition method:
Provide jar package download, which can be directly imported into your project Use [jar package download address (click here)](https://www.onbuka.cn/sms-api1)
you can find our SDK here, if you use the general pom.xml
``` java
<dependency>
    <groupId>com.onbuka.api</groupId>
    <artifactId>java-sdk</artifactId>
    <version>1.0.0</version>
</dependency>
```

[TOC]

## [ACCOUNT-SDK](http://gitlab.skyline.com/skyline/buka/buka-sdk/java-sdk/-/wikis/ACCOUNT-SDK)

> ACCOUNT-SDK provides user balance and other related functions
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("youKey","youSecret");
AccountSdkClient accountSdkClient = AccountSdkClient.getInstance(apiData);
```
### Balance Query
>Description: The protocol is used to get account balance
``` java
String result = accountSdkClient.getbalanceV3(apiUrl);
```
Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| balance|    Actual account balance | String |
| gift|   Gifted account balance | String |
| credit|   Credit account balance | String |


Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "balance": "99.990000",
  "gift": "50.00000",
  "credit": "0"
}
```


---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>



## SMS-SDK

> SMS-SDK Provide SMS module related methods
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("youKey","youSecret");
SmsSdkClient smsSdkClient = SmsSdkClient.getInstance(apiData);
```

### Sending Messages
>Description: The protocol is used to send SMS, supporting single number or multiple numbers, Support GET or POST, GET can support 100 numbers once, POST can support 1000 numbers once.

``` java
SendSmsDTO sendSmsDTO = new SendSmsDTO();
sendSmsDTO.setAppId("appId");
sendSmsDTO.setNumbers("numbers");
sendSmsDTO.setSenderId("senderId");
sendSmsDTO.setContent("content");
String result =  smsSdkClient.sendSmsV3(sendSmsDTO,apiUrl);
```

Request Parameters Description: SendSmsDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId| App ID (Account Management – App Management -appId properties) |  Yes|String|
| numbers|  Receiving number, multiple numbers should be separated with comma GET can support 100 numbers once, POST can support 1000 numbers once） |  Yes|String|
| content|    SMS content，length should not be over the 1024 characters.(GET should use urlEncode） |Yes|String|
| senderId|  Sender number（name） | No|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|



Response parameter description:
| parameter|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| success|   Number of successful submitted numbers | String |
| fail|   Number of failure submitted numbers | String |
| array|   The number of Successful Submitted Array | JSONArray|
| msgId|   Submitted numbers id corresponding to platform| String |
| number|  Submitted numbers | String |

Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "success": "2",
  "fail": "0",
  "array":[
    {
      "msgId": "2108021054011000095",
      "number": "91856321412"
    },
    {
      "msgId": "2108021059531000096",
      "number": "91856321413"
    }
  ]
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>


### Get Report
>Description: The protocol is used to query the submission result of specific msgId array(From beginning time to ending time, only the SMS records of the last 90-120 days can be queried)

``` java
 ReportDTO reportDTO = new ReportDTO();
 reportDTO.setAppId("appId");
 reportDTO.setMsgIds("123,456");
 String result = smsSdkClient.getReport(reportDTO,apiUrl);
```

Request Parameters Description: ReportDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId| App ID (SMS-SMS APP) |  Yes|String|
| numbers|  Platform id returned by sendsms protocol response. multiple id should be separated with comma. 200 msgId query can be supported once |  Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|




Response parameter description:
| parameter|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| success|   Number of successful submitted numbers | String |
| fail|   Number of failure submitted numbers | String |
| sending|  Number of sending messages | String |
| nofound|   The number of nofound messages by ID(Contains SMS messages in the queue) | String |
| array|   The number of Successful Submitted Array | JSONArray|
| &nbsp;&nbsp;msgId|   Submitted numbers id corresponding to platform| String |
| &nbsp;&nbsp;number|  Submitted numbers | String |
| &nbsp;&nbsp;receiveTime| Receive time ISO8601 standard tine format (2021-02-12T09:30:03+08:00) | String |
| &nbsp;&nbsp;status|  Messages status：0: sent successfully, -1：sent in, 1：sent failed(Does not contain messages in the queue) | String |

Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "success": "2",
  "fail": "0",
  "sending": "0",
  "nofound": "0",
  "array": [
    {
      "msgId": "2108021054011000095",
      "number": "91856321412",
      "receiveTime": "2021-02-12T09:30:03+08:00",
      "status": "0"
    },
    {
      "msgId": "2108021059531000096",
      "number": "91856321413",
      "receiveTime": "2021-02-12T09:30:03+08:00",
      "status": "0"
    }
  ]
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>

### Get SMS Report by Time Slot
>Description: The protocol is used to get SMS report by time slot(Support the query of SMS records in the last 90 days, with the maximum query time interval of 31 days).

``` java
ReportTimeDTO reportTimeDTO = new ReportTimeDTO();
reportTimeDTO.setAppId("appId");
reportTimeDTO.setStartTime("startTime");
reportTimeDTO.setEndTime("endTime");
String result = smsSdkClient.getSentRcd(reportTimeDTO,apiUrl);
```

Request Parameters Description: ReportTimeDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId| App ID (SMS-SMS APP) |  Yes|String|
| startTime| Beginning time of query, ISO8601 standard time format UrlEncode(2021-02-12T00:00:00+08:00) |  Yes|String|
| endTime| Ending time of query, ISO8601 standard time format UrlEncode(2021-02-12T23:59:59+08:00) |  Yes|String|
| startIndex|The starting subscript of the query ( Max 50,000 results can be returned by one query as default. This function and be used for multiple queries when results over 50,000) | No（Default 0）|Int|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|



Response parameter description:
| parameter|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| success|   Number of successful submitted numbers | String |
| fail|   Number of failure submitted numbers | String |
| array|   Json array with submission results | JSONArray|
| &nbsp;&nbsp;msgId|   Submitted numbers id corresponding to platform| String |
| &nbsp;&nbsp;number|  Submitted numbers | String |
| &nbsp;&nbsp;receiveTime| Receive time ISO8601 standard tine format (2021-02-12T09:30:03+08:00) | String |
| &nbsp;&nbsp;status|  Messages status: 0:sent successfully, 2:sent failed| String |

Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "success": "2",
  "fail": "0",
  "array": [
    {
      "msgId": "2108021054011000095",
      "number": "91856321412",
      "receiveTime": "2021-02-12T09:30:03+08:00",
      "status": "0"
    },
    {
      "msgId": "2108021059531000096",
      "number": "91856321413",
      "receiveTime": "2021-02-12T09:30:03+08:00",
      "status": "0"
    }
  ]
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>

### Batch Sending Multi Content SMS
>Description: Batch sending multi content SMS

``` java
          BatchSendContentSmsDTO batchSendContentSmsDTO = new BatchSendContentSmsDTO();
          batchSendContentSmsDTO.setAppId("123");
          List<ContentSmsDTO> contentSmsDTOList = new ArrayList<>();
          ContentSmsDTO contentSmsDTO = new ContentSmsDTO();
          contentSmsDTO.setContent("test123");
          contentSmsDTO.setNumbers("123,456");
          contentSmsDTO.setOrderId("1");
          contentSmsDTO.setSenderId("123");
          contentSmsDTOList.add(contentSmsDTO);
          batchSendContentSmsDTO.setArray(contentSmsDTOList);
          String result =  smsSdkClient.batchSendSms(batchSendContentSmsDTO,apiUrl);
```

Request Parameters Description:  BatchSendContentSmsDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId| App ID (SMS-SMS APP) |  Yes|String|
| array| Json gather|  Yes|String|
| numbers| SMS Receiving Phone Number(COMMA required between each phone number) |  Yes|String|
| content|SMS content, length should not be over the 1024 characters.(GET should use urlEncode) | Yes|String|
| senderId|sender number(name) | No|String|
| orderId|customer id | No|String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|



Response parameter description:
| parameter|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| success|   Number of successful submitted numbers | String |
| fail|   Number of failure submitted numbers | String |
| array|   Json gather| JSONArray|
| &nbsp;&nbsp;msgId|   Submitted numbers id corresponding to platform| String |
| &nbsp;&nbsp;number|  Submitted numbers | String |
| &nbsp;&nbsp;orderId| customer id | String |

Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "success": "4",
    "fail": "0",
    "array": [
        {
            "msgId": "2207201629421000001",
            "number": "86156584848",
            "orderId": "123"
        },
        {
            "msgId": "2207201629421000002",
            "number": "86156584848",
            "orderId": null
        },
        {
            "msgId": "2207201629431000003",
            "number": "86156584848",
            "orderId": "4545"
        },
        {
            "msgId": "2207201629431000004",
            "number": "86156584848",
            "orderId": null
        }
    ]
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>


### Two-Way SMS Inquire
>Description:  Query the user specified interval reply message, the biggest query time interval for a month, the minimum starting time for the 2022-07-01 T00:00:00 + 08:00.

``` java
          RecordMoDTO recordMoDTO = new RecordMoDTO();
          recordMoDTO.setAppId("appId");
          recordMoDTO.setCurrent(1L);
          recordMoDTO.setSize(15L);
          RecordMoInfoDTO recordMoInfoDTO = new RecordMoInfoDTO();
          recordMoInfoDTO.setStrTime("satrtTime");
          recordMoInfoDTO.setEndTime("endTime");
          recordMoDTO.setParams(recordMoInfoDTO);
          String result = smsSdkClient.recordMo(recordMoDTO,apiUrl);
```

Request Parameters Description:  BatchSendContentSmsDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId| App ID (SMS-SMS APP) |  Yes|String|
| current| Json gather|  Yes|Int|
| size| Number displayed on each page: 1-100 |  Yes|Int|
| params|Parameters on each page | Yes|JSONObject|
| strTime|Starting time of inquiry ISO8601 standard time format 2022-08-01T00:00:00+08:00 | Yes|String|
| endTime|Ending time of inquiry ISO8601 standard time format 2022-08-31T00:00:00+08:00| Yes|String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|




Response parameter description:
| parameter|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| data|   Data on each page | JSONObject|
| &nbsp;&nbsp;total|  Total record number | Int|
| &nbsp;&nbsp;size|   Number displayed on each page| Int|
| &nbsp;&nbsp;current| Current page number| Int|
| &nbsp;&nbsp;pages|  Total pages | Int|
| &nbsp;&nbsp;records| Data set | JSONArray|
| &nbsp;&nbsp;&nbsp;&nbsp;number|   Sender number |  String|
| &nbsp;&nbsp;&nbsp;&nbsp;sendId|   Send id |  String|
| &nbsp;&nbsp;&nbsp;&nbsp;receiveTime|   Received time of inquiry ISO8601 standard time format 2022-08-01T00:00:00+08:00 |  String|
| &nbsp;&nbsp;&nbsp;&nbsp;content|   SMS content |  String|
| &nbsp;&nbsp;&nbsp;&nbsp;mcc|   mcc |  Int|
| &nbsp;&nbsp;&nbsp;&nbsp;mnc|   mnc |  Int|
| &nbsp;&nbsp;&nbsp;&nbsp;operator| Operator |  String|
| &nbsp;&nbsp;&nbsp;&nbsp;pricedetail| Fee details |  JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pay| Total cost|  String|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chargeCnt| Number of billing entries|  Int|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;currency| Currency|  String|
|  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;price| Unit|  String|

Response Sample：
``` json
{
    "status":"0",
    "reason":"success",
    "data":{
        "total":2,
        "size":10,
        "current":1,
        "pages":1,
        "records":[
            {
                "number":"91850000000",
                "sendId":"buka",
                "receiveTime":"2022-08-01T17:41:07+08:00",
                "content":"hello",
                "mcc":404,
                "mnc":-1,
                "operator":"India",
                "pricedetail":{
                    "pay":"0.1",
                    "chargeCnt":1,
                    "currency":"EUR",
                    "price":"0.1"
                }
            }
        ]
    }
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>

---------------------------------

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
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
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


## OTP-SDK

> opt-related functional modules
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("key","secret");
OtpSdkClient otpSdkClient = OtpSdkClient.getInstance(apiData);
```

### Add Verification Code Application
>Description: Create the verification code application through the API.
``` java
VerificationCodeDTO verificationCodeDTO = new VerificationCodeDTO();
verificationCodeDTO.setName("name");
verificationCodeDTO.setCodeExpiry(123);
Map periodTotalSendLimit = new HashMap();
periodTotalSendLimit.put("enabled",true);
periodTotalSendLimit.put("unit",100);
periodTotalSendLimit.put("period",1);
periodTotalSendLimit.put("limit",2);
Map periodPhoneSendLimit = new HashMap();
periodPhoneSendLimit.put("enabled",true);
periodPhoneSendLimit.put("unit",100);
periodPhoneSendLimit.put("period",1);
periodPhoneSendLimit.put("limit",2);
verificationCodeDTO.setPeriodPhoneSendLimit(periodPhoneSendLimit);
verificationCodeDTO.setPeriodTotalSendLimit(periodTotalSendLimit);
String result = otpSdkClient.appAdd(verificationCodeDTO,apiUrl);
```
Request Parameters Description:  VerificationCodeDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| name|Application name, 4-32 characters, not allow to duplicate| Yes|String|
| codeExpiry|The validity period of the sent verification code is 1-60 minutes, the integer value can be selected, and it is 5 minutes by default.|  No|Int|
| periodTotalSendLimit| The limit on the number sent in a period|  No|Map|
|  &nbsp;&nbsp;enabled|Enable switch, and off by default|No|Boolean|
|  &nbsp;&nbsp;unit|Period unit: 1-day, 2-hour, 3-minute, 4-second, when enabled is on, this parameter becomes required|No|Int|
|  &nbsp;&nbsp;period|The period is 1-90, when enabled is on, this parameter becomes required|No|Int|
|  &nbsp;&nbsp;limit|The limit is 1-10 billion. When enabled is on, this parameter becomes required|No|Int|
| periodPhoneSendLimit| The limit on the number sent in a period|  No|Map|
|  &nbsp;&nbsp;enabled|Enable switch, and off by default|No|Boolean|
|  &nbsp;&nbsp;unit|Period unit: 1-day, 2-hour, 3-minute, 4-second, when enabled is on, this parameter becomes required|No|Int|
|  &nbsp;&nbsp;period|The period is 1-90, when enabled is on, this parameter becomes required|No|Int|
|  &nbsp;&nbsp;limit|The limit is 1-10 billion. When enabled is on, this parameter becomes required|No|Int|




Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;name|Application name|String|
| &nbsp;&nbsp;codeExpiry|The validity period of the sent verification code|Int|
| &nbsp;&nbsp;appId|Application id|String|
| &nbsp;&nbsp;createTime|Create time|String|
| &nbsp;&nbsp;periodTotalSendLimit|Details of the number limit sent in the period|JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;unit|Period unit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;period|Period|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;limit|Limit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;enabled|Enable switch|Boolean|
| &nbsp;&nbsp;periodPhoneSendLimit|Details of frequent limit sent to the same number in the period|JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;unit|Period unit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;period|Period|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;limit|Limit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;enabled|Enable switch|Boolean|



Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "name": "test_app",
        "appId": "mRELxtHc",
        "periodTotalSendLimit": {
            "unit": 1,
            "period": 7,
            "limit": 50000,
            "enabled": true
        },
        "periodPhoneSendLimit": {
            "unit": null,
            "period": null,
            "limit": null,
            "enabled": false
        },
        "codeExpiry": 5,
        "createTime": "2022-01-01T00:00:00+08:00"
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Update the Verification Code Application
>Description: Update the verification code application information through the API.
``` java
VerificationCodeDTO verificationCodeDTO = new VerificationCodeDTO();
verificationCodeDTO.setAppId( "appId");
verificationCodeDTO.setName("name");
verificationCodeDTO.setCodeExpiry(123);
Map periodTotalSendLimit = new HashMap();
periodTotalSendLimit.put("enabled",true);
periodTotalSendLimit.put("unit",100);
periodTotalSendLimit.put("period",1);
periodTotalSendLimit.put("limit",2);
Map periodPhoneSendLimit = new HashMap();
periodPhoneSendLimit.put("enabled",true);
periodPhoneSendLimit.put("unit",100);
periodPhoneSendLimit.put("period",1);
periodPhoneSendLimit.put("limit",2);
verificationCodeDTO.setPeriodPhoneSendLimit(periodPhoneSendLimit);
verificationCodeDTO.setPeriodTotalSendLimit(periodTotalSendLimit);
String result = otpSdkClient.appUpdate(verificationCodeDTO,apiUrl);
```
Request Parameters Description:  VerificationCodeDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| name|Application name, 4-32 characters, not allow to duplicate| Yes|String|
| codeExpiry|The validity period of the sent verification code is 1-60 minutes, the integer value can be selected, and it is 5 minutes by default.|  No|Int|
| appId|Application id, return when adding| Yes|String|
| periodTotalSendLimit| The limit on the number sent in a period|  No|Map|
|  &nbsp;&nbsp;enabled|Enable switch, and off by default|No|Boolean|
|  &nbsp;&nbsp;unit|Period unit: 1-day, 2-hour, 3-minute, 4-second, when enabled is on, this parameter becomes required|No|Int|
|  &nbsp;&nbsp;period|The period is 1-90, when enabled is on, this parameter becomes required|No|Int|
|  &nbsp;&nbsp;limit|The limit is 1-10 billion. When enabled is on, this parameter becomes required|No|Int|
| periodPhoneSendLimit| The limit on the number sent in a period|  No|Map|
|  &nbsp;&nbsp;enabled|Enable switch, and off by default|No|Boolean|
|  &nbsp;&nbsp;unit|Period unit: 1-day, 2-hour, 3-minute, 4-second, when enabled is on, this parameter becomes required|No|Int|
|  &nbsp;&nbsp;period|The period is 1-90, when enabled is on, this parameter becomes required|No|Int|
|  &nbsp;&nbsp;limit|The limit is 1-10 billion. When enabled is on, this parameter becomes required|No|Int|




Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;name|Application name|String|
| &nbsp;&nbsp;codeExpiry|The validity period of the sent verification code|Int|
| &nbsp;&nbsp;appId|Application id|String|
| &nbsp;&nbsp;createTime|Create time|String|
| &nbsp;&nbsp;periodTotalSendLimit|Details of the number limit sent in the period|JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;unit|Period unit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;period|Period|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;limit|Limit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;enabled|Enable switch|Boolean|
| &nbsp;&nbsp;periodPhoneSendLimit|Details of frequent limit sent to the same number in the period|JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;unit|Period unit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;period|Period|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;limit|Limit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;enabled|Enable switch|Boolean|



Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "name": "test_app",
        "appId": "mRELxtHc",
        "periodTotalSendLimit": {
            "unit": 1,
            "period": 7,
            "limit": 50000,
            "enabled": true
        },
        "periodPhoneSendLimit": {
            "unit": null,
            "period": null,
            "limit": null,
            "enabled": false
        },
        "codeExpiry": 5,
        "createTime": "2022-01-01T00:00:00+08:00"
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>



### Details of Verification Code Application
>Description: Obtain the application details of the specified verification code through the API.
``` java
String appId = "appId";
String result = otpSdkClient.appDetails(appId,apiUrl);
```
Request Parameters Description:  appId
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id, return when adding| Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;name|Application name|String|
| &nbsp;&nbsp;codeExpiry|The validity period of the sent verification code|Int|
| &nbsp;&nbsp;appId|Application id|String|
| &nbsp;&nbsp;createTime|Create time|String|
| &nbsp;&nbsp;periodTotalSendLimit|Details of the number limit sent in the period|JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;unit|Period unit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;period|Period|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;limit|Limit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;enabled|Enable switch|Boolean|
| &nbsp;&nbsp;periodPhoneSendLimit|Details of frequent limit sent to the same number in the period|JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;unit|Period unit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;period|Period|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;limit|Limit|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;enabled|Enable switch|Boolean|



Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "name": "test_app",
        "appId": "mRELxtHc",
        "periodTotalSendLimit": {
            "unit": 1,
            "period": 7,
            "limit": 50000,
            "enabled": true
        },
        "periodPhoneSendLimit": {
            "unit": null,
            "period": null,
            "limit": null,
            "enabled": false
        },
        "codeExpiry": 5,
        "createTime": "2022-01-01T00:00:00+08:00"
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Add Verification Code Template
>Description: Create a verification code template through the API.

``` java
TemplateDTO templateDTO = new TemplateDTO();
templateDTO.setAppId("appId");
templateDTO.setCodeLength(1);
templateDTO.setCodeType(1);
templateDTO.setLanguage("CN");
templateDTO.setName("name");
templateDTO.setMaxDuration(2);
templateDTO.setText("text");
templateDTO.setRepeatCnt(3);
templateDTO.setSpeechRate(4);
templateDTO.setSenderId("senderId");
String result = otpSdkClient.templateAdd(templateDTO,apiUrl);
```
Request Parameters Description:  TemplateDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id| Yes|String|
| name|Template name, 4-32 characters, and not allow to duplicate| Yes|String|
| text|Template content, 1-256 characters, the template content must contain ##code##| Yes|String|
| codeType|Verification code length [4, 10], default 4| No|Int|
| codeLength|Verification code length [4, 10], default 4| No|Int|
| speechRate|Speech rate [0, 100], default 50| No|Int|
| language|Language {Chinese: CN,English: EN,Vietnamese: VN,Japanese: JP,Arabic: ARBGerman: DE,Hindi: IN,Italian: IT,Korean: KR,Russian: RU,Spanish: ES,Portuguese: PT,Indonesian: IDN,Bangladesh: BD}and it is EN by default| No|String|
| maxDuration|Maximum call duration [5, 599] seconds, and it is 59 seconds by default| No|String|
| repeatCnt|Play times [1, 10], and play 1 time by default| No|String|
| senderId|Sender id| No|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;templateId|Template id|Int|
| &nbsp;&nbsp;appId|Application id|String|
| &nbsp;&nbsp;name|Template name|String|
| &nbsp;&nbsp;text|Template content|String|
| &nbsp;&nbsp;codeType|Verification code type: 1.NUMERIC, 2.ALPHA, 3.ALPHANUMERIC, 4.HEX|Int|
| &nbsp;&nbsp;codeLength|Verification code length [4, 10]|Int|
| &nbsp;&nbsp;speechRate|Speech rate [0, 100]|Int|
| &nbsp;&nbsp;language|Language {CN, EN, JP, VN}|String|
| &nbsp;&nbsp;maxDuration|Maximum call duration [5,599] seconds|Int|
| &nbsp;&nbsp;repeatCnt|Play times [1, 10]|Int|
| &nbsp;&nbsp;senderId|Sender id|String|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "templateId":1,
        "appId":"mRELxtHc",
        "name":"demo",
        "text":" ##code## is your verification,expires in 5 minutes!",
        "codeType":1,
        "codeLength":4,
        "speechRate":50,
        "language":"EN",
        "maxDuration":59,
        "repeatCnt":1,
        "senderId":"BUKA"
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Update Verification Code Template
>Description: Update verification code template information through the API.

``` java
TemplateDTO templateDTO = new TemplateDTO();
templateDTO.setTemplateId("templateId");
templateDTO.setCodeLength(1);
templateDTO.setCodeType(1);
templateDTO.setLanguage("CN");
templateDTO.setName("name");
templateDTO.setMaxDuration(2);
templateDTO.setText("text");
templateDTO.setRepeatCnt(3);
templateDTO.setSpeechRate(4);
templateDTO.setSenderId("senderId");
String result = otpSdkClient.templateUpdate(templateDTO);
```
Request Parameters Description:  TemplateDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| templateId|Template id| Yes|String|
| name|Template name, 4-32 characters, and not allow to duplicate| Yes|String|
| text|Template content, 1-256 characters, the template content must contain ##code##| Yes|String|
| codeType|Verification code length [4, 10], default 4| No|Int|
| codeLength|Verification code length [4, 10], default 4| No|Int|
| speechRate|Speech rate [0, 100], default 50| No|Int|
| language|Language {Chinese: CN,English: EN,Vietnamese: VN,Japanese: JP,Arabic: ARBGerman: DE,Hindi: IN,Italian: IT,Korean: KR,Russian: RU,Spanish: ES,Portuguese: PT,Indonesian: IDN,Bangladesh: BD}and it is EN by default| No|String|
| maxDuration|Maximum call duration [5, 599] seconds, and it is 59 seconds by default| No|String|
| repeatCnt|Play times [1, 10], and play 1 time by default| No|String|
| senderId|Sender id| No|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;templateId|Template id|Int|
| &nbsp;&nbsp;appId|Application id|String|
| &nbsp;&nbsp;name|Template name|String|
| &nbsp;&nbsp;text|Template content|String|
| &nbsp;&nbsp;codeType|Verification code type: 1.NUMERIC, 2.ALPHA, 3.ALPHANUMERIC, 4.HEX|Int|
| &nbsp;&nbsp;codeLength|Verification code length [4, 10]|Int|
| &nbsp;&nbsp;speechRate|Speech rate [0, 100]|Int|
| &nbsp;&nbsp;language|Language {CN, EN, JP, VN}|String|
| &nbsp;&nbsp;maxDuration|Maximum call duration [5,599] seconds|Int|
| &nbsp;&nbsp;repeatCnt|Play times [1, 10]|Int|
| &nbsp;&nbsp;senderId|Sender id|String|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "templateId":1,
        "appId":"mRELxtHc",
        "name":"demo",
        "text":" ##code## is your verification,expires in 5 minutes!",
        "codeType":1,
        "codeLength":4,
        "speechRate":50,
        "language":"EN",
        "maxDuration":59,
        "repeatCnt":1,
        "senderId":"BUKA"
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Query Verification Code Template Collection
>Description: Obtain all verification code templates under the current user.

``` java
String result = otpSdkClient.templateList(apiUrl);
```

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;templateId|Template id|Int|
| &nbsp;&nbsp;appId|Application id|String|
| &nbsp;&nbsp;name|Template name|String|
| &nbsp;&nbsp;text|Template content|String|
| &nbsp;&nbsp;codeType|Verification code type: 1.NUMERIC, 2.ALPHA, 3.ALPHANUMERIC, 4.HEX|Int|
| &nbsp;&nbsp;codeLength|Verification code length [4, 10]|Int|
| &nbsp;&nbsp;speechRate|Speech rate [0, 100]|Int|
| &nbsp;&nbsp;language|Language {Chinese: CN,English: EN,Vietnamese: VN,Japanese: JP,Arabic: ARBGerman: DE,Hindi: IN,Italian: IT,Korean: KR,Russian: RU,Spanish: ES,Portuguese: PT,Indonesian: IDN,Bangladesh: BD}and it is EN by default|String|
| &nbsp;&nbsp;maxDuration|Maximum call duration [5,599] seconds|Int|
| &nbsp;&nbsp;repeatCnt|Play times [1, 10]|Int|
| &nbsp;&nbsp;senderId|Sender id|String|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": [
        {
            "templateId":1,
            "appId":"mRELxtHc",
            "name":"demo",
            "text":" ##code## is your verification,expires in 5 minutes!",
            "codeType":1,
            "codeLength":4,
            "speechRate":50,
            "language":"EN",
            "maxDuration":59,
            "repeatCnt":1,
            "senderId":"BUKA"
        }
    ]
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Query the Details of a Single Verification Code Template
>Description: Obtain the details of the specified verification code template through the API.

``` java
String templateId = "templateId";
String result = otpSdkClient.templateDetails(templateId,apiUrl);
```
Request Parameters Description:  templateId
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| templateId|Template id |  Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;templateId|Template id|Int|
| &nbsp;&nbsp;appId|Application id|String|
| &nbsp;&nbsp;name|Template name|String|
| &nbsp;&nbsp;text|Template content|String|
| &nbsp;&nbsp;codeType|Verification code type: 1.NUMERIC, 2.ALPHA, 3.ALPHANUMERIC, 4.HEX|Int|
| &nbsp;&nbsp;codeLength|Verification code length [4, 10]|Int|
| &nbsp;&nbsp;speechRate|Speech rate [0, 100]|Int|
| &nbsp;&nbsp;language|Language {Chinese: CN,English: EN,Vietnamese: VN,Japanese: JP,Arabic: ARBGerman: DE,Hindi: IN,Italian: IT,Korean: KR,Russian: RU,Spanish: ES,Portuguese: PT,Indonesian: IDN,Bangladesh: BD}and it is EN by default|String|
| &nbsp;&nbsp;maxDuration|Maximum call duration [5,599] seconds|Int|
| &nbsp;&nbsp;repeatCnt|Play times [1, 10]|Int|
| &nbsp;&nbsp;senderId|Sender id|String|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "templateId":1,
        "appId":"mRELxtHc",
        "name":"demo",
        "text":" ##code## is your verification,expires in 5 minutes!",
        "codeType":1,
        "codeLength":4,
        "speechRate":50,
        "language":"EN",
        "maxDuration":59,
        "repeatCnt":1,
        "senderId":"BUKA"
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>



### Send the Verification Code
>Description: Send SMS verification code through the API.

``` java
VerificationDTO verificationDTO = new VerificationDTO();
verificationDTO.setTemplateId(1);
verificationDTO.setChannel("channel");
verificationDTO.setAppId("appId");
verificationDTO.setTo("to");
verificationDTO.setFlowId(1);
verificationDTO.setOrderId("2");
String result = otpSdkClient.verificationSend(verificationDTO,apiUrl);
```
Request Parameters Description:  VerificationDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Template|  Yes|String|
| templateId|Template|  Yes|Int|
| flowId|Task Flow ID|  No|Int|
| to|Receiving number, 10-14 digits composed of country code + mobile phone number form characters.|Yes|String|
| channel|Channel type [sms, call], default sms| No|String|
| orderId|The serial number of the third-party platform, which needs to be globally unique, 0-64 characters|  No|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;verificationId|Message id|String|
| &nbsp;&nbsp;to|Receiving number|String|
| &nbsp;&nbsp;channel|Channel type [sms, call]|String|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "verificationId": "22206051443051000003",
        "to": "8613500000000",
        "channel": "sms"
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Resend Verification Code
>Description: Resend the specified message id verification code through the API, and return the new message id.

``` java
VerificationResendDTO verificationResendDTO = new VerificationResendDTO();
verificationResendDTO.setVerificationId("verificationId");
verificationResendDTO.setChannel("channel");
String result = otpSdkClient.verificationResend(verificationResendDTO,apiUrl);
```
Request Parameters Description:  VerificationResendDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| verificationId|Message id|  Yes|String|
| channel|Channel type [sms, call], default sms|  No|Int|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;verificationId|Message id|String|
| &nbsp;&nbsp;to|Receiving number|String|
| &nbsp;&nbsp;channel|Channel type [sms, call]|String|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "verificationId": "22206051443051000004",
        "to": "8613500000000",
        "channel": "sms"
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>

### Check Verification Code
>Description: Check whether the verification code of the specified message id is correct through the API.

``` java
VerifyDTO verifyDTO = new VerifyDTO();
verifyDTO.setVerificationId("verificationId");
verifyDTO.setCode("code");
String result = otpSdkClient.verificationVerify(verifyDTO,apiUrl);
```
Request Parameters Description:  VerifyDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| verificationId|Message id|  Yes|String|
| code|Verification code, 4-10 characters|  Yes|String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;verificationId|Message id|String|
| &nbsp;&nbsp;to|Receiving number|String|
| &nbsp;&nbsp;channel|Channel type [sms, call]|String|
| &nbsp;&nbsp;matched|Verification result of verification code [0 verification successful, 1. sending, 2. verification failed, 3. non-existent verificationId, 4. used verificationId, 5. verification code timeout]|Int|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "verificationId": "22206051443051000003",
        "to": "8613500000000",
        "channel": "sms",
        "matched": 0
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Details of Verification Code Record
>Description: Query the details of the specified message id record through the API.

``` java
String verificationId = "verificationId";
String result = otpSdkClient.verificationRecord(verificationId,apiUrl);
```
Request Parameters Description:  verificationId
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| verificationId|Message id|  Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;verificationId|Message id|String|
| &nbsp;&nbsp;verifications|Details of verification result| JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;matched|Verification result of verification code [ -1 not verified, 0 verification successful, 1. sending, 2. verification failed, 3. non-existent verificationId]|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;verifiedDate|Verification time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;oriReceiver|Receiving number|String|
| &nbsp;&nbsp;&nbsp;&nbsp;channel|Channel type [sms, call]|String|
| &nbsp;&nbsp;&nbsp;&nbsp;orderId|The serial number of the third-party platform, which needs to be globally unique|String|
| &nbsp;&nbsp;sms|SMS record details, verifications.channel=sms, return this object| JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;submitTm|Submission time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;sendTm|Sending time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;doneTm|Completion time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;mcc|mcc|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;mnc|mnc|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;sender|Sender id|String|
| &nbsp;&nbsp;&nbsp;&nbsp;chargeCnt|Number of billing entries|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;pay|Total cost|String|
| &nbsp;&nbsp;&nbsp;&nbsp;status|SMS sending status - 1 sending 0 success 1 failure|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;reason|Description of failure reason|String|
| &nbsp;&nbsp;call|Voice record details, verifications.channel=call, return this object|JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;terminationCode|Send status 0 success other failure|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;terminationReason|Description of status code|String|
| &nbsp;&nbsp;&nbsp;&nbsp;submitTime|Submission time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;callTime|Call time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;ringingTime|Ring time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;answerTime|Answer time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;hangupTime|Hang-up time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;callDuration|Call duration|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;chargedDuration|Charge duration|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;displayNum|Display number|String|
| &nbsp;&nbsp;&nbsp;&nbsp;billPeriodstring|Billing period|String|
| &nbsp;&nbsp;&nbsp;&nbsp;code|Regional suppliers|String|
| &nbsp;&nbsp;&nbsp;&nbsp;rate|Rate|String|
| &nbsp;&nbsp;&nbsp;&nbsp;costEur|Amount of consumptionate|String|





verifications.channel=sms response example:
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "verificationId": "22206051443051000004",
        "verifications":{
            "matched":0,
            "verifiedDate":"2022-01-01T00:00:10+08:00",
            "oriReceiver":"8613500000000",
            "channel":"sms",
            "orderId":null
        },
        "sms": {
            "submitTm":"2022-01-01T00:00:00+08:00",
            "sendTm":"2022-01-01T00:00:01+08:00",
            "doneTm":"2022-01-01T00:00:02+08:00",
            "mcc":404,
            "mnc":-1,
            "sender":null,
            "chargeCnt":2,
            "pay":"0.015",
            "status":0,
            "reason":"success"
        },
        "call": null
    }
}
```

verifications.channel=call response example:
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "verificationId": "22206051443051000004",
        "verifications":{
            "matched":0,
            "verifiedDate":"2022-01-01T00:00:10+08:00",
            "oriReceiver":"8613500000000",
            "channel":"call",
            "orderId":null
        },
        "call": {
            "terminationCode":0,
            "terminationReason":"success",
            "submitTime":"2022-01-01T00:00:00+08:00",
            "callTime":"2022-01-01T00:00:01+08:00",
            "ringingTime":"2022-01-01T00:00:02+08:00",
            "answerTime":"2022-01-01T00:00:05+08:00",
            "hangupTime":"2022-01-01T00:00:10+08:00",
            "callDuration":5,
            "chargedDuration":5,
            "displayNum":null,
            "billPeriodstring":"20+20",
            "code":"91",
            "rate":"0.015",
            "costEur":"0.015"
        },
        "sms":null
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### New Task Flow
>Description: Create a task flow through the interface.

``` java
TaskFlowDTO taskFlowDTO = new TaskFlowDTO();
List<FlowDTO> flowDTOList = new ArrayList<>();
taskFlowDTO.setName("test task flow");

FlowDTO flowDTO = new FlowDTO();
flowDTO.setStatus(1);
flowDTO.setChannelCut(1);
flowDTO.setChannel("channel");
flowDTO.setWaitingTime(123456789);
flowDTOList.add(flowDTO);

FlowDTO flowDTO1 = new FlowDTO();
flowDTO1.setStatus(1);
flowDTO1.setChannelCut(1);
flowDTO1.setChannel("channel");
flowDTO1.setWaitingTime(123456789);
flowDTOList.add(flowDTO1);
taskFlowDTO.setFlowDTOList(flowDTOList);
String result = otpSdkClient.flowAdd(taskFlowDTO,apiUrl);
```
Request Parameters Description:  TaskFlowDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| name|The template, 4-32 characters, no duplicates allowed under user|  Yes|String|
| flow|Task flow node|  Yes|FlowDTOArray|
| &nbsp;&nbsp;waitingTime|Waiting time(s) 30-120|Yes|Int|
| &nbsp;&nbsp;status|Status 1 send failure (send failure/report failure), 2 unchecked (including check failure)|Yes|Int|
| &nbsp;&nbsp;channel|Channel type [sms, call]|Yes|String|
| &nbsp;&nbsp;channelCut|Whether to switch the channel to send (0 switch 1 no switch)|No|Int|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Response parameter details| JSONObject |
| &nbsp;&nbsp;flowId|Task flow ID|Int|
| &nbsp;&nbsp;name|Template name, 4-32 characters, no duplicates allowed under user|String|
| &nbsp;&nbsp;flow|CTask flow node|JSONArray |
| &nbsp;&nbsp;&nbsp;&nbsp;waitingTime|Waiting time(s) 30-120|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;status|Status 1 send failure (send failure/report failure), 2 unchecked (including check failure)|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;channel|Channel type [sms, call]|String|
| &nbsp;&nbsp;&nbsp;&nbsp;channelCut|Whether to switch the channel to send (0 switch 1 no switch)|Int|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "flowId": 1,
        "name": "Test Task Flow",
        "flow": [
            {
                "waitingTime": 30,
                "status": 1,
                "channel": "sms",
                "channelCut": 0
            }
        ]
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>



### Update Task Flow
>Description: Updates the task flow through the interface.

``` java
TaskFlowDTO taskFlowDTO = new TaskFlowDTO();
List<FlowDTO> flowDTOList = new ArrayList<>();
taskFlowDTO.setFlowId("flowId");
taskFlowDTO.setName("test task flow");

FlowDTO flowDTO = new FlowDTO();
flowDTO.setStatus(1);
flowDTO.setChannelCut(1);
flowDTO.setChannel("channel");
flowDTO.setWaitingTime(123456789);
flowDTOList.add(flowDTO);

FlowDTO flowDTO1 = new FlowDTO();
flowDTO1.setStatus(1);
flowDTO1.setChannelCut(1);
flowDTO1.setChannel("channel");
flowDTO1.setWaitingTime(123456789);
flowDTOList.add(flowDTO1);
taskFlowDTO.setFlowDTOList(flowDTOList);
String result = otpSdkClient.flowUpdate(taskFlowDTO,apiUrl);
```
Request Parameters Description:  TaskFlowDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| flowId|The Task Flow ID|  Yes|String|
| name|The template, 4-32 characters, no duplicates allowed under user|  Yes|String|
| flow|Task flow node|  Yes|FlowDTOArray|
| &nbsp;&nbsp;waitingTime|Waiting time(s) 30-120|Yes|Int|
| &nbsp;&nbsp;status|Status 1 send failure (send failure/report failure), 2 unchecked (including check failure)|Yes|Int|
| &nbsp;&nbsp;channel|Channel type [sms, call]|Yes|String|
| &nbsp;&nbsp;channelCut|Whether to switch the channel to send (0 switch 1 no switch)|No|Int|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Response parameter details| JSONObject |
| &nbsp;&nbsp;flowId|Task flow ID|Int|
| &nbsp;&nbsp;name|Template name, 4-32 characters, no duplicates allowed under user|String|
| &nbsp;&nbsp;flow|CTask flow node|JSONArray |
| &nbsp;&nbsp;&nbsp;&nbsp;waitingTime|Waiting time(s) 30-120|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;status|Status 1 send failure (send failure/report failure), 2 unchecked (including check failure)|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;channel|Channel type [sms, call]|String|
| &nbsp;&nbsp;&nbsp;&nbsp;channelCut|Whether to switch the channel to send (0 switch 1 no switch)|Int|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "flowId": 1,
        "name": "Test Task Flow Test Task Flow",
        "flow": [
            {
                "waitingTime": 30,
                "status": 1,
                "channel": "sms",
                "channelCut": 0
            }
        ]
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Query a Single Task Stream
>Description: Get the details of the specified task flow through the interface.

``` java
String flowId = "flowId";
String result = otpSdkClient.flowDetails(flowId,apiUrl);
```
Request Parameters Description:  flowId
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| flowId|The Task Flow ID|  Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Response parameter details| JSONObject |
| &nbsp;&nbsp;flowId|Task flow ID|Int|
| &nbsp;&nbsp;name|Template name, 4-32 characters, no duplicates allowed under user|String|
| &nbsp;&nbsp;flow|CTask flow node|JSONArray |
| &nbsp;&nbsp;&nbsp;&nbsp;waitingTime|Waiting time(s) 30-120|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;status|Status 1 send failure (send failure/report failure), 2 unchecked (including check failure)|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;channel|Channel type [sms, call]|String|
| &nbsp;&nbsp;&nbsp;&nbsp;channelCut|Whether to switch the channel to send (0 switch 1 no switch)|Int|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "flowId": 1,
        "name": "Test Task Flow",
        "flow": [
            {
                "waitingTime": 30,
                "status": 1,
                "channel": "sms",
                "channelCut": 0
            }
        ]
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Query All Task Flow
>Description: Get all task streams under the current user.

``` java
String result = otpSdkClient.flowList(apiUrl);
```

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Response parameter details| JSONObject |
| &nbsp;&nbsp;flowId|Task flow ID|Int|
| &nbsp;&nbsp;name|Template name, 4-32 characters, no duplicates allowed under user|String|
| &nbsp;&nbsp;flow|CTask flow node|JSONArray |
| &nbsp;&nbsp;&nbsp;&nbsp;waitingTime|Waiting time(s) 30-120|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;status|Status 1 send failure (send failure/report failure), 2 unchecked (including check failure)|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;channel|Channel type [sms, call]|String|
| &nbsp;&nbsp;&nbsp;&nbsp;channelCut|Whether to switch the channel to send (0 switch 1 no switch)|Int|




Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": [
        {
            "flowId": 1,
            "name": "Test Task Flow one",
            "flow": [
                {
                    "waitingTime": 30,
                    "status": 2,
                    "channel": "sms",
                    "channelCut": 0
                }
            ]
        },
        {
            "flowId": 2,
            "name": "Test Task Flow two",
            "flow": [
                {
                    "waitingTime": 30,
                    "status": 1,
                    "channel": "sms",
                    "channelCut": 0
                }
            ]
        }
    ]
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>



### Custom Flow Number Query
>Description: Query sending records by running number.

``` java
VerificationOrderRecordDTO verificationOrderRecordDTO = new VerificationOrderRecordDTO();
verificationOrderRecordDTO.setOrderId("orderId");
verificationOrderRecordDTO.setAppId("appId");
String result = otpSdkClient.verificationOrderRecord(verificationOrderRecordDTO,apiUrl);
```
Request Parameters Description:  VerificationOrderRecordDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Applicationid|  Yes|String|
| orderId|Third-party stream number|Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Details of response parameters| JSONObject |
| &nbsp;&nbsp;orderId|Third-party platform stream number, must be globally unique|String|
| &nbsp;&nbsp;flowId|Task flow ID|Int|
| &nbsp;&nbsp;verifications|Details of verification result| JSONObject|
| &nbsp;&nbsp;&nbsp;&nbsp;matched|Verification result of verification code [ -1 not verified, 0 verification successful, 1. sending, 2. verification failed, 3. non-existent verificationId]|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;verifiedDate|Verification time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;oriReceiver|Receiving number|String|
| &nbsp;&nbsp;&nbsp;&nbsp;channel|Channel type [sms, call]|String|
| &nbsp;&nbsp;sms|SMS record details, verifications.channel=sms, return this object| JSONArray|
| &nbsp;&nbsp;&nbsp;&nbsp;submitTm|Submission time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;sendTm|Sending time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;doneTm|Completion time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;mcc|mcc|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;mnc|mnc|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;sender|Sender id|String|
| &nbsp;&nbsp;&nbsp;&nbsp;chargeCnt|Number of billing entries|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;pay|Total cost|String|
| &nbsp;&nbsp;&nbsp;&nbsp;status|SMS sending status - 1 sending 0 success 1 failure|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;reason|Description of failure reason|String|
| &nbsp;&nbsp;call|Voice record details, verifications.channel=call, return this object|JSONArray|
| &nbsp;&nbsp;&nbsp;&nbsp;terminationCode|Send status 0 success other failure|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;terminationReason|Description of status code|String|
| &nbsp;&nbsp;&nbsp;&nbsp;submitTime|Submission time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;callTime|Call time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;ringingTime|Ring time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;answerTime|Answer time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;hangupTime|Hang-up time|String|
| &nbsp;&nbsp;&nbsp;&nbsp;callDuration|Call duration|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;chargedDuration|Charge duration|Int|
| &nbsp;&nbsp;&nbsp;&nbsp;displayNum|Display number|String|
| &nbsp;&nbsp;&nbsp;&nbsp;billPeriodstring|Billing period|String|
| &nbsp;&nbsp;&nbsp;&nbsp;code|Regional suppliers|String|
| &nbsp;&nbsp;&nbsp;&nbsp;rate|Rate|String|
| &nbsp;&nbsp;&nbsp;&nbsp;costEur|Amount of consumptionate|String|





Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "data": {
        "orderId": "1234566",
        "flowId": 1,
        "verifications": {
            "matched": 0,
            "verifiedDate": "2022-07-12T13:39:47+08:00",
            "oriReceiver": "8613500000000",
            "channel": "call",
            "orderId": "1234566"
        },
        "sms": [
            {
                "submitTm": "2022-07-12T13:39:45+08:00",
                "sendTm": "2022-07-12T13:39:45+08:00",
                "doneTm": "2022-07-12T13:39:49+08:00",
                "mcc": 460,
                "mnc": 10,
                "sender": "",
                "chargeCnt": 1,
                "pay": "0.000002",
                "status": 0,
                "reason": "successR"
            }
        ],
        "call": [
            {
                "terminationCode": 100005,
                "terminationReason": "Temporarily Unavailable",
                "submitTime": "2022-07-12T13:59:55+08:00",
                "callTime": "2022-07-12T13:59:56+08:00",
                "ringingTime": "2022-07-12T13:59:56+08:00",
                "answerTime": "2022-07-12T13:59:56+08:00",
                "hangupTime": "2022-07-12T13:59:56+08:00",
                "callDuration": 0,
                "chargedDuration": 0,
                "displayNum": null,
                "billPeriodstring": "20+20",
                "code": "661",
                "rate": "0.138",
                "costEur": "0"
            }
        ]
    }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Send Routine OTP
>Description: Send Routine OTP.

``` java
VerificationSendRuleDTO verificationSendRuleDTO = new VerificationSendRuleDTO();
verificationSendRuleDTO.setAppId("appId");
verificationSendRuleDTO.setOrderId("orderId");
verificationSendRuleDTO.setCode("code");
verificationSendRuleDTO.setChannel("channel");
verificationSendRuleDTO.setFlowId(1);
verificationSendRuleDTO.setTo("to");
verificationSendRuleDTO.setTemplateId(1);
String result = otpSdkClient.verificationSendRule(verificationSendRuleDTO,apiUrl);
```
Request Parameters Description:  VerificationSendRuleDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id, 4-32 characters|  Yes|String|
| templateId|Template id|  No|String|
| code|Verification code, 1-10 characters|  Yes|String|
| flowId|Task Flow ID|  No|String|
| to|Receiving number, 10-14 digits composed of country code + mobile phone number form characters.|  Yes|String|
| channel|Channel type [sms, call], default sms|No|String|
| orderId|The serial number of the third-party platform, which needs to be globally unique, 0-64 characters|No|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|
| data|Response parameter details| JSONObject |
| &nbsp;&nbsp;verificationId|Message id|String|
| &nbsp;&nbsp;to|Receiving number|String|
| &nbsp;&nbsp;channel|Channel type [sms, call]|String|




Response Sample：
``` json
{
  "status": "0",
  "reason": "success",
  "data": {
    "verificationId": "1230215090140000001",
    "to": "8613500000000",
    "channel": "sms"
  }
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>


### Backfill Rate Callback
>Description: Backfill Rate Callback.

``` java
BackfillRateDTO backfillRateDTO = new BackfillRateDTO();
backfillRateDTO.setBackfillNow("BackfillNow");
backfillRateDTO.setBackfillCardinalNumber("number");
backfillRateDTO.setBackfillNumber("number");
backfillRateDTO.setAppId("appId");
backfillRateDTO.setMcc("mcc");
backfillRateDTO.setCallbackTime("time");
String result = otpSdkClient.backfillRate(backfillRateDTO,apiUrl);
```
Request Parameters Description:  BackfillRateDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id, 4-32 characters|  Yes|String|
| mcc|Country code|  Yes|String|
| backfillNumber|Backfill number|  No|String|
| backfillCardinalNumber|Backfill cardinal number|  No|String|
| backfillNow|Backfill rate, between, at most two decimal places|  Yes|String|
| callbackTime|Update time, ISO8601 standard time format (2023-02-01T00:00:00+08:00)|  Yes|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|Description of failure reason |String|




Response Sample：
``` json
{
  "status": "0",
  "reason": "success"
}
```
<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>
<br/>













---------------------------
## EMAIL-SDK

> EMAIL-SDK provides mail-related functional
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("youKey","youSecret");
EmailSdkClient emailSdkClient = EmailSdkClient.getInstance(apiData);
```
### Send Email
>Description: You can send HTML or TEXT email via this API for trigger type email (CAPTCHA, transaction type).
>
``` java
SendEmailDTO sendEmailDTO = new SendEmailDTO();
sendEmailDTO.setAppId("appId");
sendEmailDTO.setFromEmailAddress("fromEmailAddress");
sendEmailDTO.setToAddress("toAdress");
sendEmailDTO.setSubject("subject");
sendEmailDTO.setTemplateID("tempId");
sendEmailDTO.setTemplateData("tempData");
sendEmailDTO.setAdFlag(1);
String result = emailSdkClient.sendEmail(sendEmailDTO,apiUrl);
```
Request Parameters Description:  sendEmailDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id (mail-mail application) |  Yes |String|
| fromEmailAddress|The Mail address configured in the BUKA, For example, noreply@mail.buka.com|  Yes |String|
| toAddress|Recipient addresses, multiple email addresses can be separated by English commas, up to 50 addresses. If you have more recipients, you can use the Batch Send Email API. For example, noreply@smail.buka.com, noreply1@mail.buka.com|  No|String|
| subject|Email subject, recommended to fill in, word limit (1~100 characters) |  Yes |String|
| templateID|Template IDs configured in the BUKA for review and approval |  Yes |String|
| templateData|If there are variable parameters in the template, it is recommended to pass the value key-value when sending, For example, { "code":"1234" } |  No|String|
| adFlag|Whether to add an ad tag. 0: Add no tag; 1: Add before the subject; 2: Add after the subject. |  No|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| "0"means successful, others than 0 means failure, seeing [Email Status code](https://www.onbuka.com/sms-api1/#s2) description|  String   |
| reason|   Failure reason description |  String|
| success|   Number of email delivery successes | String |
| fail|   Number of email delivery failures | String |
| emailState|  Submission Status: Failed, Successful| String |
| remark|   Description of success/failure | String |
| array|  Json array with submission results| JSONArray|
|&nbsp;&nbsp;emailId|  Submitted numbers id corresponding to platform | String |
|&nbsp;&nbsp;toAddress|   Submitted numbers(email addresses) | String |

>Note: After submitting and sending emails successfully, the system will generate a platform emailId for each successfully submitted number, and subsequent customers can check the delivery results of the email according to this emailId.

Response Sample：
``` json
{
    "status": "0",
    "reason": null,
    "success": "Success",
    "fail": "Failure to check email address:0; duplicate email address:0;",
    "array": [
        {
            "emailId": "2208061540441000001",
            "toAddress": "1ce.12@qq.com"
        },
        {
            "emailId": "2208061540441000002",
            "toAddress": "123@qq.com"
        },
        {
            "emailId": "2208061540451000003",
            "toAddress": "1234@163.com"
        }
    ],
    "emailState": "Success",
    "remark": "Total 3 sending address, successfully sent:3"
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>


### Batch Send Email

>Description: You can send TEXT or HTML email in bulk through this API, which is suitable for marketing and notification email. Before sending bulk email, you need to create recipient list, Mail address and email template.

``` java
BatchSendEmailDTO batchSendEmailDTO = new BatchSendEmailDTO();
batchSendEmailDTO.setAppId("appId");
batchSendEmailDTO.setFromEmailAddress("fromEmailAddress");
batchSendEmailDTO.setReceiverId("receiverId");
batchSendEmailDTO.setSubject("subject");
batchSendEmailDTO.setTemplateID("tempId");
batchSendEmailDTO.setAdFlag(1);
String result = emailSdkClient.batchSendEmail(batchSendEmailDTO,apiUrl);
```
Request Parameters Description:  sendEmailDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id (mail-mail application) |  Yes |String|
| fromEmailAddress|The Mail address configured in the BUKA, For example, noreply@mail.buka.com|  Yes |String|
| receiverId|Recipient list ID configured in buka platform. If there is a variable, the value of the variable in the template will be taken when sending|  No|String|
| subject|Email subject, recommended to fill in, word limit (1~100 characters) |  Yes |String|
| templateID|Template IDs configured in the BUKA for review and approval |  Yes |String|
| url|Callback URL |  Yes|String|
| adFlag|Whether to add an ad tag. 0: Add no tag; 1: Add before the subject; 2: Add after the subject. |  No|String|

Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| "0"means successful, others than 0 means failure, seeing [Email Status code](https://www.onbuka.com/sms-api1/#s2) description|  String   |
| reason|   Failure reason description |  String|
| taskId|  Task ID | String |


>Note: After the successful submission of sending emails, the system will give a task ID, and according to the callback URL the program will push to send information.

Response Sample：
``` json
{
    "status": "0",
    "reason": null,
    "taskId": "630361b19ef86e51f4de07f1"
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>


### Sending Results

>Description: Query the delivery results of the specified emailId set.

``` java
SendEmailRcdDTO sendEmailRcdDTO = new SendEmailRcdDTO();
sendEmailRcdDTO.setAppId("appId");
sendEmailRcdDTO.setEmailId("emailId");
String result = emailSdkClient.getSendEmailRcd(sendEmailRcdDTO,apiUrl);
```
Request Parameters Description:  sendEmailDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id (mail-mail application) |  Yes |String|
| emailId|sendEmail interface response returns the platform id, batchSendEmail interface platform callback ID, multiple separated by English commas. Maximum 200 emailIds for a single query|  Yes |String|


Request Parameters Description:  apiUrl
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| apiUrl|Non-required parameter, not passed. By default, the system matching apiUrl is used |  No|String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| "0"means successful, others than 0 means failure, seeing [Email Status code](https://www.onbuka.com/sms-api1/#s2) description|  String   |
| success|   Number of email delivery successes |  String|
| fail|  Number of email delivery failures| String |
| sending|  Number of messages being sent| String |
| nofound|  Number of Id not found (including emails in queue)| String |
| array|  Json array with submission results| JSONArray|
| &nbsp;&nbsp;emailId|  Submitted numbers id corresponding to platform| String |
| &nbsp;&nbsp;toAddress|  Submitted numbers(email addresses)| String |
| &nbsp;&nbsp;receiveTime|  Sending time, ISO8601 standard time format (2021-02-12T09:30:03+08:00)| String |
| &nbsp;&nbsp;status|  Sent status: 0:sent successfully, -1:sent in, 1:sent failed| String |


>Note: After the successful submission of sending emails, the system will give a task ID, and according to the callback URL the program will push to send information.

Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "success": "0",
    "fail": "2",
    "sending": "0",
    "nofound": "0",
    "array": [
        {
            "emailId": "2208031112341000001",
            "toAddress": "123@qq.com",
            "receiveTime": "",
            "status": "1"
        },
        {
            "emailId": "2208031112361000002",
            "toAddress": "1234@163.com",
            "receiveTime": "",
            "status": "1"
        }
    ]
}
```

<span style="float:right">[**TOP**](#buka-java-sdk-instructions-for-use)</span>