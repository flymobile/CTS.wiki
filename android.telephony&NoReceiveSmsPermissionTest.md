# 信息测试失败

>  android.telephony.cts.MmsTest#testSendMmsMessage
>  android.telephony.cts.SimRestrictedApisTest#testInjectSmsPdu
>  android.telephony.cts.SmsManagerTest#testSendAndReceiveMessages
>  android.telephony.gsm.cts.SmsManagerTest#testSendAndReceiveMessages
>  android.permission.cts.NoSystemFunctionPermissionTest#testSendSms
>  android.permission2.cts.NoReceiveSmsPermissionTest#testReceiveTextMessage

此类异常由双卡项目SIM管理中信息未默认一张SIM，导致message无法发送，修改SIM 信息默认即可