> android.app.cts.SystemFeaturesTest#testLiveWallpaperFeature    

### Fail信息
> -- testLiveWallpaperFeature    fail    junit.framework.AssertionFailedError: PackageManager#hasSystemFeature should NOT return true for android.software.live_wallpaper at junit.framework.Assert.fail(Assert.java:50)


### 解决方法：

修改：baseline/packages/wallpapers/LivePicker/android.software.live_wallpaper.xml

修改记录：-    <feature name="android.software.live_wallpaper" />

•    <!--feature name="android.software.live_wallpaper" /-->