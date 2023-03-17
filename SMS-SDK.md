[TOC]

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