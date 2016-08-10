> com.android.cts.devicepolicy.CustomDeviceOwnerTest#testOwnerChangedBroadcast    
****
> com.android.cts.devicepolicy.LauncherAppsSingleUserTest#testLauncherCallbackPackageAddedMainUser    
> com.android.cts.devicepolicy.LauncherAppsSingleUserTest#testLauncherCallbackPackageChangedMainUser
> com.android.cts.devicepolicy.LauncherAppsSingleUserTest#ttestLauncherCallbackPackageRemovedMainUser    

### FAIL异常信息：
****
> -- testOwnerChangedBroadcast    fail    junit.framework.AssertionFailedError at junit.framework.Assert.fail(Assert.java:48)

> com.android.cts.devicepolicy.LauncherAppsSingleUserTest
> -- testLauncherCallbackPackageAddedMainUser    fail    junit.framework.AssertionFailedError at junit.framework.Assert.fail(Assert.java:48)
> -- testLauncherCallbackPackageChangedMainUser    fail    junit.framework.AssertionFailedError at junit.framework.Assert.fail(Assert.java:48)
> -- testLauncherCallbackPackageRemovedMainUser    fail    junit.framework.AssertionFailedError at junit.framework.Assert.fail(Assert.java:48)

### 解决方法：
****
修改：ProjectConfig.mk（关闭低内存的内存优化）
修改记录：-CONFIG_LOWMEMORY = yes
+CONFIG_LOWMEMORY = no