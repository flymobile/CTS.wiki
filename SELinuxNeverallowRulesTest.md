> android.cts.security.SELinuxNeverallowRulesTest#testNeverallowRules107        

### Fail信息
> -- testNeverallowRules107        fail    junit.framework.AssertionFailedError: The following errors were encountered when validating the SELinuxneverallow rule: neverallow system_server sdcard_type:file { { getattr open read ioctl lock } { open append write } };


### 解决方法：

路径：baseline/device/xxxxx/common/sepolicy/system_server.te
      baseline/external/sepolicy/system_server.te

撤回提交记录：

git revert 。。。。。