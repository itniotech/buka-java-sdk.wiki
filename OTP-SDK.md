[TOC]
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
templateDTO.setText("Template content, 1-256 characters, the template content must contain ##code##");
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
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
<span style="float:right">[**TOP**](#otp-sdk)</span>
<br/>













---------------------------