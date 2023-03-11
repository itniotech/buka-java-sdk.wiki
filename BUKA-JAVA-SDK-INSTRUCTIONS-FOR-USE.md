# BUKA-JAVA-SDK INSTRUCTIONS FOR USE
**BUKA-JAVA-SDK** Integrate APIs in many Skyline products to facilitate customer connection. Currently the SDK includes the following modules
- **USER-SDK**  : user information-related functional modules
- **SMS-SDK** : SMS-related functional modules
- **VOICE-SDK** : voice-related functional modules
- **EMAIL-SDK** : Mail-related functional modules
- **OPT-SDK** : OPT-related functional modules
- **AIVOICE-SDK**: AI voice-related functional modules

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

## USER-SDK

> USER-SDK provides user balance and other related functions
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("youKey","youSecret","");
UserSdkClient userSdkClient = UserSdkClient.getInstance(apiData);
```
### Get user balance
``` java
String result = userSdkClient.getbalanceV3();
```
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




## SMS-SDK

> SMS-SDK Provide SMS module related methods
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("youKey","youSecret","apiUrl");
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
String result =  smsSdkClient.sendSmsV3(sendSmsDTO);
```

Request Parameters Description: SendSmsDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId| App ID (Account Management – App Management -appId properties) |  Yes|String|
| numbers|  Receiving number, multiple numbers should be separated with comma GET can support 100 numbers once, POST can support 1000 numbers once） |  Yes|String|
| content|    SMS content，length should not be over the 1024 characters.(GET should use urlEncode） |Yes|String|
| senderId|  Sender number（name） | No|String|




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

### Get Report
>Description: The protocol is used to query the submission result of specific msgId array(From beginning time to ending time, only the SMS records of the last 90-120 days can be queried)

``` java
 ReportDTO reportDTO = new ReportDTO();
 reportDTO.setAppId("appId");
 reportDTO.setNumbers("123,456");
 String result = smsSdkClient.getReport(reportDTO);
```

Request Parameters Description: ReportDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId| App ID (SMS-SMS APP) |  Yes|String|
| numbers|  Platform id returned by sendsms protocol response. multiple id should be separated with comma. 200 msgId query can be supported once |  Yes|String|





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
| msgId|   Submitted numbers id corresponding to platform| String |
| number|  Submitted numbers | String |
| receiveTime| Receive time ISO8601 standard tine format (2021-02-12T09:30:03+08:00) | String |
| status|  Messages status：0: sent successfully, -1：sent in, 1：sent failed(Does not contain messages in the queue) | String |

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

### Get SMS Report by Time Slot
>Description: The protocol is used to get SMS report by time slot(Support the query of SMS records in the last 90 days, with the maximum query time interval of 31 days).

``` java
ReportTimeDTO reportTimeDTO = new ReportTimeDTO();
reportTimeDTO.setAppId("appId");
reportTimeDTO.setStartTime("startTime");
reportTimeDTO.setEndTime("endTime");
String result = smsSdkClient.getSentRcd(reportTimeDTO);
```

Request Parameters Description: ReportTimeDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId| App ID (SMS-SMS APP) |  Yes|String|
| startTime| Beginning time of query, ISO8601 standard time format UrlEncode(2021-02-12T00:00:00+08:00) |  Yes|String|
| endTime| Ending time of query, ISO8601 standard time format UrlEncode(2021-02-12T23:59:59+08:00) |  Yes|String|
| startIndex|The starting subscript of the query ( Max 50,000 results can be returned by one query as default. This function and be used for multiple queries when results over 50,000) | No（Default 0）|Int|





Response parameter description:
| parameter|    Description| type|
| :-------- | :--------:| :--: |
| status| Status code, 0 succeeded, other failures see [status code description](https://www.onbuka.com/sms-api1/#s1) |  String   |
| reason|   Failure reason description |  String|
| success|   Number of successful submitted numbers | String |
| fail|   Number of failure submitted numbers | String |
| array|   Json array with submission results | JSONArray|
| msgId|   Submitted numbers id corresponding to platform| String |
| number|  Submitted numbers | String |
| receiveTime| Receive time ISO8601 standard tine format (2021-02-12T09:30:03+08:00) | String |
| status|  Messages status: 0:sent successfully, 2:sent failed| String |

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
