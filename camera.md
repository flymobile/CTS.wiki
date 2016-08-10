## Case01

> android.hardware.cts.CameraGLTest#testCameraToSurfaceTextureMetadata


###  Fail信息

> -- testCameraToSurfaceTextureMetadata    fail    junit.framework.AssertionFailedError: Too many frame intervals out of frame rate bounds: 99, limit 4 at junit.framework.Assert.fail(Assert.java:50)

### 解决方案

        Camera的条件：
        1.  保证前后摄像头都不要被遮挡。
        2.  保证环境亮度，lv值至少在60以上。
        在main log中搜索：aaa_state_camera_preview: lv
        3.  保证preview的帧率至少在24fps以上，capture的帧率在15fps以上
        4.  feature table中，preview size跟picture 的size满足如下条件：
        1）preview size的最大值不能大于picture size的最大值。
        2）preview size 最大值的比例跟picture size的最大值比例要保持一致，比例差值不大于+-0.001。
        （ 不建议preview size 最大值配置跟picture size最大值一样，因为preview size设置过大，会比较耗memory，很可能出现out of memory的情况，建议比例一致即可，preview size 最大值配置跟屏幕分辨率接近就行）。
        3）picture size跟preview size的宽高必须是16的倍数
        5  Feature Table fps range:
        请根据camera sensor的能力来填写fps range信息。Google CTS要求至少有一条range是在min <= 15, max >= 30, 且必须有fixed fps: 30；还有一个原则是： 最小不要小于5fps.
        另外，由于video mode night需要15fps, video可能还需要20fps.
         一般的配置如下(Base: 1000x)：
        (5000,30000),
        (15000,15000),     // 如果fps性能偏差，可以改成(5000,15000)
        (20000,20000),
        (30000,30000),     //  一定需要有
        如支持PIP, 还需要配置:(24000,24000)
        Driver需要实现对于max framerate的控制，这个其实就是Fixed Framerate的含义。
        因为Camera Sensor可能在不同光源下fps会自动调整，默认我们在足够明亮的环境下，所以设定max framerate其实就是指把sensor固定在max framerate这种fps下。当然，实际上，会有一定误差。
        RAW Sensor:
        实现SENSOR_FEATURE_SET_MAX_FRAME_RATE_BY_SCENARIO
        SENSOR_FEATURE_GET_DEFAULT_FRAME_RATE_BY_SCENARIO
        YUV Sensor:
        实现SENSOR_FEATURE_SET_VIDEO_MODE
        有些driver中会hardcode写死支持某些特定fps, 这种情况就需要根据情况修正或者放宽fps range. 
        修改：
        1.    baseline/kernel-3.18/drivers/misc/xxxxx/imgsensor/src/XXXX/camera_project/XXX
        2.    baseline/vendor/xxxxx/proprietary/custom/XXXX/hal/sendepfeature（后置摄像头）
        3.    baseline/vendor/xxxxx/proprietary/custom/XXXX/hal/sendepfeature（前置摄像头各种size的更改尤其是fps的修改）


## Case02

> android.hardware.camera2.cts.RecordingTest#testBasicRecording    
> android.hardware.camera2.cts.RecordingTest#ttestRecordingFromPersistentSurface    


###  Fail信息

> -- testBasicRecording    fail    junit.framework.AssertionFailedError: Frame rate range [20, 20] (for profile ID 2) must be one of the camera device available FPS range! at junit.framework.Assert.fail(Assert.java:50)
> -- testRecordingFromPersistentSurface    fail    junit.framework.AssertionFailedError: Frame rate range [20, 20] (for profile ID 2) must be one of the camera device available FPS range! at junit.framework.Assert.fail(Assert.java:50)

### 解决方案
        1.     查看设备信息
         Camera：CAM[1]：xxxxxmipiraw   （后置摄像头）main camera  
                   CAM[2]：xxxxxxxxxxxxxxx（前置摄像头）sub camera
           2.    路径：vendor/mediatek/proprietary/custom/xxxx/hal/sendepfeature/下修改对应的配置
           //  Preview Frame Rate Range
               FTABLE_CONFIG_AS_TYPE_OF_USER(
                   KEY_AS_(CameraParameters::KEY_PREVIEW_FPS_RANGE),
                   SCENE_AS_DEFAULT_SCENE(
                       ITEM_AS_DEFAULT_("30000,30000"),
                       ITEM_AS_USER_LIST_(
                       "(10000,30000)",
                           "(15000,15000)",
                       +   "(20000,20000)",
                           "(24000,24000)",
                           "(30000,30000)",
                           "(60000,60000)",
                           "(120000,120000)",
                       )
                   ),
               )
              
