[TOC]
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

<span style="float:right">[**TOP**](#email-sdk)</span>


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

<span style="float:right">[**TOP**](#email-sdk)</span>