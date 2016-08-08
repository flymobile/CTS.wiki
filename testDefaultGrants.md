> com.google.android.xts.permissions.DefaultPermissionGrantPolicyTest#testDefaultGrants

**fail 信息(一)如下：**
***

> junit.framework.AssertionFailedError: Permission:android.permission.RECORD_AUDIO cannot be granted by default to package:com.google.android.googlequicksearchbox
> Permission:android.permission.CALL_PHONE cannot be granted by default to package:com.android.launcher3

* 针对第一条 Permission:android.permission.RECORD_AUDIO cannot be granted by default to package:com.google.android.googlequicksearchbox 在低端机中有waive ，相关文件让ODM向芯片商要
* 针对第二条 Permission:android.permission.CALL_PHONE cannot be granted by default to package:com.android.launcher3 则是由于在第一次启动进入待机时，弹出权限提示，选择“Allow”【允许】引起的，避免出现此条出现，请在启动进入待机时，弹出权限提示，选择“Deny”【禁止】


**fail 信息(二)如下：**
***
>  junit.framework.AssertionFailedError: Permission:android.permission.WRITE_EXTERNAL_STORAGE cannot be granted by default to package:com.google.android.music
> Permission:android.permission.READ_EXTERNAL_STORAGE cannot be granted by default to package:com.google.android.music
>  

此条需ODM修改！