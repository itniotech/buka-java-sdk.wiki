[TOC]
## EMAIL-SDK

> EMAIL-SDK provides mail-related functional

> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("youKey","youSecret","baseUrl");
EmailSdkClient emailSdkClient = EmailSdkClient.getInstance(apiData);
```
>Note: baseUrl is not a required parameter and is not passed by default. It is only required if the API address changes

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
sendEmailDTO.setLanguage("en");
String result = emailSdkClient.sendEmail(sendEmailDTO);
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
| adFlag|Whether to add an ad tag. 0: Add no tag; 1: Add before the subject; 2: Add after the subject. |  No|Int|
| language|Language enumeration, if not passed, use the default template, such as: en, zh; |  No|String|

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

<span style="float:right">[**TOP**](#email-sdk)</span>


### Batch Send Email

>Description: You can send TEXT or HTML email in bulk through this API, which is suitable for marketing and notification email. Before sending bulk email, you need to create recipient list, Mail address and email template.

``` java
BatchSendEmailDTO batchSendEmailDTO = new BatchSendEmailDTO();
batchSendEmailDTO.setAppId("appId");
batchSendEmailDTO.setFromEmailAddress("fromEmailAddress");
batchSendEmailDTO.setReceiverId("receiverId");
batchSendEmailDTO.setSubject("subject");
batchSendEmailDTO.setTemplateID("tempId");
batchSendEmailDTO.setUrl("backUrl");
batchSendEmailDTO.setAdFlag(1);
batchSendEmailDTO.setLanguage("en");
batchSendEmailDTO.setTriggerID(123);
String result = emailSdkClient.batchSendEmail(batchSendEmailDTO);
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
| triggerID |Trigger ID |  No|Int|
| language|Language enumeration, if not passed, use the default template, such as: en, zh; |  No|String|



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

<span style="float:right">[**TOP**](#email-sdk)</span>


### Sending Results

>Description: Query the delivery results of the specified emailId set.

``` java
SendEmailRcdDTO sendEmailRcdDTO = new SendEmailRcdDTO();
sendEmailRcdDTO.setAppId("appId");
sendEmailRcdDTO.setEmailId("emailId");
String result = emailSdkClient.getSendEmailRcd(sendEmailRcdDTO);
```
Request Parameters Description:  sendEmailDTO
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id (mail-mail application) |  Yes |String|
| emailId|sendEmail interface response returns the platform id, batchSendEmail interface platform callback ID, multiple separated by English commas. Maximum 200 emailIds for a single query|  Yes |String|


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

<span style="float:right">[**TOP**](#email-sdk)</span>


### Query the Template Information

>Description:  Query the template information configured by the platform.

``` java
EmailTemplateDTO emailTemplateDTO = new EmailTemplateDTO();
emailTemplateDTO.setAppId("appId");
emailTemplateDTO.setTemplateName("templateName");
emailTemplateDTO.setTemplateStatus(1);
emailTemplateDTO.setLanguage("en");
String result = emailSdkClient.getListEmailTemplates(emailTemplateDTO);
```
Request Parameters Description:  EmailTemplateDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id (mail-mail application) |  Yes |String|
| templateName|Fuzzy search for template name|  No|String|
| templateStatus|Template status: 0-Approved, 1-Checking, 2-Not approved, 3-Draft|  No|Int|
| language|Language enumeration, if not passed, use the default template, such as: en, zh; |  No|String|

Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| "0"means successful, others than 0 means failure, seeing [Email Status code](https://www.onbuka.com/sms-api1/#s2) description|  String   |
| reason|   Failure reason description |  String|
| templateContent| The following 5 array fields| Array|
| &nbsp;&nbsp;templateID| Template ID| Int|
| &nbsp;&nbsp;templateName|  Template name| String |
| &nbsp;&nbsp;templateStatus|  Template status: 0-Approved, 1-Checking, 2-Not approved, 3-Draft| Int|
| &nbsp;&nbsp;createTime|  Date created| String |
| &nbsp;&nbsp;reviewReason|  Check reasons| String |


Response Sample：
``` json
{
    "status": "0",
    "reason": "success",
    "templateContent":[
        {
            "templateID":10001,
            "templateName":"templateName",
            "templateStatus":0,
            "createTime":"2023-03-20 09:34:58",
            "reviewReason":"Check failure reason"
        }
     ]
}
```

<span style="float:right">[**TOP**](#email-sdk)</span>


### Query the Recipient List Information

>Description:  Query the recipient list information configured by the platform.

``` java
EmailReceiverDTO receiverDTO = new EmailReceiverDTO();
receiverDTO.setAppId("appId");
receiverDTO.setReceiversName("name");
String result = emailSdkClient.getListReceivers(receiverDTO);
```
Request Parameters Description:  EmailReceiverDTO 
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id (mail-mail application) |  Yes |String|
| receiversName|Fuzzy search for recipient list name|  No|String|

Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| "0"means successful, others than 0 means failure, seeing [Email Status code](https://www.onbuka.com/sms-api1/#s2) description|  String   |
| reason|   Failure reason description |  String|
| receiverData| The following 5 array fields| Array|
| &nbsp;&nbsp;receiverId| Recipient list ID| String|
| &nbsp;&nbsp;receiversName|  Recipient list name| String |
| &nbsp;&nbsp;count|Total number of recipient addresses| Int|
| &nbsp;&nbsp;desc| Recipient list description. Note: This field may return null, indicating that no valid value was retrieved. |
| &nbsp;&nbsp;createTime|  Date created| String |


Response Sample：
``` json
{
    "status":"0",
    "reason":"success",
    "templateContent":[
        {
            "receiverId":1000001,
            "receiversName":"receiversName",
            "count":0,
            "createTime":"2023-03-20 09:34:58",
            "desc":"receiverInformation"
        }
    ]
}
```

<span style="float:right">[**TOP**](#email-sdk)</span>


### Query the Sender Information

>Description:  Query the sender information configured by the platform.
``` java
String appId = "appId";
String result = emailSdkClient.getListEmailAddress(appId);
```
Request Parameters Description:  
| parameters|    Description|Required| type|
| :-------- | :--------:| :--: |:--: |
| appId|Application id (mail-mail application) |  Yes |String|


Response parameter description:
| parameters|    Description| type|
| :-------- | :--------:| :--: |
| status| "0"means successful, others than 0 means failure, seeing [Email Status code](https://www.onbuka.com/sms-api1/#s2) description|  String   |
| reason|   Failure reason description |  String|
| senderData| The following array fields| Array|
| &nbsp;&nbsp;sender| Sender address| String|
| &nbsp;&nbsp;emailSenderName|  Sender alias. Note: This field may return null, indicating that no valid value was retrieved.| String |
| &nbsp;&nbsp;createTime|  Date created| String |


Response Sample：
``` json
{
    "status":"0",
    "reason":"success",
    "senderData":[
        {
            "sender":"123@qq.com",
            "createTime":"2023-03-20 09:34:58",
            "emailSenderName":"SenderAlias"
        }
    ]
}
```

<span style="float:right">[**TOP**](#email-sdk)</span>