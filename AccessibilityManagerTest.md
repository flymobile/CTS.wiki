> android.view.accessibility.cts.AccessibilityManagerTest#testAddAndRemoveAccessibilityStateChangeListener    
> android.view.accessibility.cts.AccessibilityManagerTest#testGetAccessibilityServiceList    
> android.view.accessibility.cts.AccessibilityManagerTest#testGetEnabledAccessibilityServiceList    
> android.view.accessibility.cts.AccessibilityManagerTest#testGetEnabledAccessibilityServiceListForType    
> android.view.accessibility.cts.AccessibilityManagerTest#testGetInstalledAccessibilityServicesList    
> android.view.accessibility.cts.AccessibilityManagerTest#testInterrupt    
> android.view.accessibility.cts.AccessibilityManagerTest#testIsTouchExplorationEnabled    
> android.view.accessibility.cts.AccessibilityManagerTest#testSendAccessibilityEvent    
> android.view.accessibility.cts.AccessibilityManagerTest#testAndroidTestCaseSetupProperly    
> android.view.accessibility.cts.AccessibilityServiceInfoTest#testAccessibilityServiceInfoForEnabledService    

## Fail 信息

> android.view.accessibility.cts.AccessibilityManagerTest
> -- testAddAndRemoveAccessibilityStateChangeListener    fail    junit.framework.AssertionFailedError: Accessibility should have been enabled by the test runner. expected:<1> but was:<0> at junit.framework.Assert.fail(Assert.java:50)
> -- testGetAccessibilityServiceList    fail    junit.framework.AssertionFailedError: Accessibility should have been enabled by the test runner. expected:<1> but was:<0> at junit.framework.Assert.fail(Assert.java:50)
> -- testGetEnabledAccessibilityServiceList    fail    junit.framework.AssertionFailedError: Accessibility should have been enabled by the test runner. expected:<1> but was:<0> at junit.framework.Assert.fail(Assert.java:50)
> -- testGetEnabledAccessibilityServiceListForType    fail    junit.framework.AssertionFailedError: Accessibility should have been enabled by the test runner. expected:<1> but was:<0> at junit.framework.Assert.fail(Assert.java:50)
> -- testGetInstalledAccessibilityServicesList    fail    junit.framework.AssertionFailedError: Accessibility should have been enabled by the test runner. expected:<1> but was:<0> at junit.framework.Assert.fail(Assert.java:50)
> -- testInterrupt    fail    junit.framework.AssertionFailedError: Accessibility should have been enabled by the test runner. expected:<1> but was:<0> at junit.framework.Assert.fail(Assert.java:50)
> -- testIsTouchExplorationEnabled    fail    junit.framework.AssertionFailedError: Accessibility should have been enabled by the test runner. expected:<1> but was:<0> at junit.framework.Assert.fail(Assert.java:50)
> -- testSendAccessibilityEvent    fail    junit.framework.AssertionFailedError: Accessibility should have been enabled by the test runner. expected:<1> but was:<0> at junit.framework.Assert.fail(Assert.java:50)
> -- testAndroidTestCaseSetupProperly    fail    junit.framework.AssertionFailedError: Accessibility should have been enabled by the test runner. expected:<1> but was:<0> at junit.framework.Assert.fail(Assert.java:50)

> android.view.accessibility.cts.AccessibilityServiceInfoTest
> -- testAccessibilityServiceInfoForEnabledService    fail    junit.framework.AssertionFailedError: There should be one speaking service. expected same:<1> was not:<0> at junit.framework.Assert.fail(Assert.java:50)


##解决方法

      修改：ProjectConfig.mk
      修改记录：-CONFIG_LOWMEMORY = yes
      +CONFIG_LOWMEMORY = no
