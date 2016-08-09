# CTS 测试项fail分析
##  蓝牙扫描失败
> android.bluetooth.cts.BluetoothLeScanTest#testBasicBleScan
> android.bluetooth.cts.BluetoothLeScanTest#testOpportunisticScan
> android.bluetooth.cts.BluetoothLeScanTest#testScanFilter

分析：
  由于蓝牙信标定位失败引起
  1. 检查定位(Location)是否开启  
  2. 测试设备周围存在多个蓝牙设备
  3. 安装 [TxEddystone-UID-release-1.0.0 (1).apk](https://github.com/flymobile/CTSTools/blob/master/app/TxEddystone-UID-release-1.0.0%20(1).apk)至辅助机，并开启