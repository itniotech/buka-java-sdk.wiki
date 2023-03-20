[TOC]

## ACCOUNT-SDK

> ACCOUNT-SDK provides user balance and other related functions
> Instantiate the key and secret obtained by the client using the platform
``` java
ApiData apiData = new ApiData("youKey","youSecret");
AccountSdkClient accountSdkClient = AccountSdkClient.getInstance(apiData,apiUrl);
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