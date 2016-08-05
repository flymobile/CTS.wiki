
> android.app.usage.cts.NetworkUsageStatsTest#testAppDetails
> android.app.usage.cts.NetworkUsageStatsTest#testAppSummary
> android.app.usage.cts.NetworkUsageStatsTest#testDeviceSummary
> android.app.usage.cts.NetworkUsageStatsTest#testUidDetails
> android.app.usage.cts.NetworkUsageStatsTest#testUserSummary

* fail分析

***
 *  此类异常在大多数项不会出现fail，若出现fail，则是由数据连接未打开引起
 *   若为双卡，则直接开启SIM1/SIM2 数据连接即可
 *   若仍然未pass，恢复出厂设置后重试