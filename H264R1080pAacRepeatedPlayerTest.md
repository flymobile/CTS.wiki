## Case01

> android.mediastress.cts.H264R1080pAacRepeatedPlayerTest#testPlay00    

### Fail信息

> -- testPlay00    fail    junit.framework.AssertionFailedError: playback /storage/emulated/0/test/bbb_short/1920x1080/mp4_libx264_libfaac/bbb_short.ffmpeg.1920x1080.mp4.libx264_10000kbps_30fps.libfaac_stereo_192kbps_48000Hz.mp4 at junit.framework.Assert.fail(Assert.java:50)

### 解决方案

修改：devices/x x x/vvvv/media_codecs_xxxxx_video.xml

       <MediaCodec name="OMX.MTK.VIDEO.DECODER.HEVC" type="video/hevc" >

-            <Limit name="size" min="16x16" max="1920x1088" />

+            <Limit name="size" min="16x16" max="1280x720" />