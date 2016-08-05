> android.hardware.cts.CameraGLTest#testCameraToSurfaceTextureMetadata

*Fail信息
***
              <TestCase name="CameraGLTest" priority="">
                  <Test name="testCameraToSurfaceTextureMetadata" result="fail" starttime="Fri Aug 05 10:08:39 CST 2016" endtime="Fri Aug 05 10:18:02 CST 2016">
                    <FailedScene message="junit.framework.AssertionFailedError: Too many frame intervals out of frame rate bounds: 98, limit 4&#13;&#10;at junit.framework.Assert.fail(Assert.java:50)&#13;">
                      <StackTrace>junit.framework.AssertionFailedError: Too many frame intervals out of frame rate bounds: 98, limit 4
      at junit.framework.Assert.fail(Assert.java:50)
      at junit.framework.Assert.assertTrue(Assert.java:20)
      at android.hardware.cts.CameraGLTest.run(CameraGLTest.java:630)
      at android.hardware.cts.CameraGLTest.runForAllCameras(CameraGLTest.java:324)
      at android.hardware.cts.CameraGLTest.testCameraToSurfaceTextureMetadata(CameraGLTest.java:507)
      at java.lang.reflect.Method.invoke(Native Method)
      at android.test.InstrumentationTestCase.runMethod(InstrumentationTestCase.java:214)
      at android.test.InstrumentationTestCase.-wrap0(InstrumentationTestCase.java)
      at android.test.InstrumentationTestCase.run(InstrumentationTestCase.java:189)
      at android.app.Instrumentation$SyncRunnable.run(Instrumentation.java:1911)
      at android.os.Handler.handleCallback(Handler.java:815)
      at android.os.Handler.dispatchMessage(Handler.java:104)
      at android.os.Looper.loop(Looper.java:207)
      at android.app.ActivityThread.main(ActivityThread.java:5728)
      at java.lang.reflect.Method.invoke(Native Method)
      at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:789)
      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:679)
      </StackTrace>
                    </FailedScene>


* 此条是由于光线较弱引起，在较亮的环境或对其补光 即可通过