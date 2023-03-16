# BUKA-JAVA-SDK INSTRUCTIONS FOR USE
**BUKA-JAVA-SDK** Integrate APIs in many Skyline products to facilitate customer connection. Currently the SDK includes the following modules
- **USER-SDK**  : user information-related functional modules
- **SMS-SDK** : sms-related functional modules
- **VOICE-SDK** : voice-related functional modules
- **EMAIL-SDK** : mail-related functional modules
- **OPT-SDK** : opt-related functional modules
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

## USER-SDK

> USER-SDK provides user balance and other related functions
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("youKey","youSecret");
UserSdkClient userSdkClient = UserSdkClient.getInstance(apiData);
```
### Get user balance
``` java
String result = userSdkClient.getbalanceV3(apiUrl);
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

-----------------------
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