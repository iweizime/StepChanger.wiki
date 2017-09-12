# 步数修改器总结

## 微信

微信的步数数据保存在`/data/data/com.tencent.mm/MicroMsg/stepcounter.cfg`和`/data/data/com.tencent.mm/MicroMsg/MM_stepcounter.cfg`。这两个文件是Java序列化数据文件，使用`ObjectInputStream`和`ObjectOutputStream`读写。

`stepcounter.cfg`中的数据是由`SensorEventListener`所在的`com.tencent.mm:exdevice`进程写入的，其格式如下：
```
{209=47669212487765, 201=11, 202=150160320, 203=45, 204=1501640915492}
```
其中
- 键值`201`对应的就是当前今日步数
- 键值`202`对应的是今日开始时间(timestamp / 10000)
- 键值`203`对应的是`step counter sensor`的步数
- 键值`204`对应的是上次保存时间
- 键值`209`对应的是`step counter sensor`的时间戳

`stepcounter.cfg`中的数据由`com.tencent.mm`进程读取并上传今日步数，然后将上传结果写入`MM_stepcounter.cfg`。`MM_stepcounter.cfg`文件格式如下：
```
{1=1501588258133, 2={"stepCounterRateUs":600000,"stepCounterSaveInterval":60000,"stepCounterSaveStep":50,"stepCounterMaxStep5m":1500,"deviceStepSwitch":1,"extStepApiSwitch":0,"stepExtConfig":{"version":1,"interval":7200},"stepCountUploadConfig":{"backgroundTimeInterval":60,"backgroundStepCountInterval":500}}, 3=1501640939165, 4=25}
```
其中：
- 键值`1`对应的是啥，没看到
- 键值`2`对应的的是配置
- 键值`3`对应的是最后上传时间
- 键值`4`对应的是最后上传步数

更改微信运动的步数很简单，只需要更改`stepcounter.cfg`文件中的当前今日步数，即`201`对应的值即可。

## QQ

QQ的步数数据保存在`/data/data/com.tencent.mobileqq/files/step.info`。这个文件是一个加密文件，用的加密算法就是腾讯常用的TEA加密算法，网上已经又很多人给出了算法代码，我也会另外的文章中给出分析。加解密所用的密钥为`4eY#X@~g.+U)2%$<`。

数据解密后，格式如下：
```
{"1504800000000_offset":0,"1504800000000_init":426,"1504800000000_total":2109,"isStepCounterEnable":true,"last_report_time":1504856818805,"1504886400000_init":2109}

```
其中：
- 前缀`1504800000000`是今日开始时间戳
- 前缀`1504886400000`是明日开始时间戳
- 键值`last_report_time`对应的是最后上传时间
- 键值`_init`就是今日开始时的`step counter sensor`的步数
- 键值`_total`是当前`step counter sensor`的步数

这个文件由`SensorEventListener`所在的`com.tencent.mobileqq:MSF`进程写入，由`com.tencent.mobileqq`进程读取并上传，然后将上传结果写回`step.info`。当前今日步数`step = _total - _init + _offset`，所以更改`_offset`即可修改今日步数。

## 支付宝

支付宝使用`SharedPreferences`保存步数数据文件，分别是`NewPedoMeter`和`NewPedometer_private`。
`NewPedoMeter_private`主要由`SensorEventLitstener`所在的`com.eg.android.AlipayGphone:ext`进程写入，的数据如下：
```
<?xml version='1.0' encoding='utf-8' standalone='yes' ?>
<map>
    <string name="stepRecord">[{&quot;biz&quot;:&quot;alipay&quot;,&quot;steps&quot;:4248,&quot;time&quot;:1504162956624}]</string>
    <boolean name="step_not_keep_reg" value="false" />
    <string name="firstStep">{&quot;biz&quot;:&quot;alipay&quot;,&quot;steps&quot;:4248,&quot;time&quot;:1504162956624}</string>
</map>
```
- 键值`stepRecord`键值对应的是一个记录数组，每条记录中的`steps`是保存的`step counter sensor`的步数，`time`是写入这条记录的时间，根据这些记录就可以算出一段时间内的步数，然后加上上次上传的步数就可以计算出当前步数了

`NewPedoMeter`数据如下：
```
<?xml version='1.0' encoding='utf-8' standalone='yes' ?>
<map>
    <boolean name="startup" value="true" />
    <string name="baseStep">{&quot;steps&quot;:1135,&quot;time&quot;:1504162956624}</string>
    <boolean name="checkuser" value="true" />
    <string name="userId">2088802851669638</string>
    <string name="last_stepinfo_today">{&quot;biz&quot;:&quot;alipay&quot;,&quot;steps&quot;:1133,&quot;time&quot;:1504162998266}</string>
</map>
```
- 键值`baseStep`是当前今日步数
`NewPedoMeter`与当前今日步数的计算无关，只是保存`com.eg.android.AlipayGphone`进程上传数据的结果。计算当前今日步数时支付宝会向服务器请求上次上传的步数和上传时间，计算上次上传已来的步数，然后加上上次上传步数就是当前步数。要更改当前今日步数，只需要更改`NewPedoMeter`中的`stepRecord`的记录即可，最简单的一种方法就是只保留`stepRecord`中的最后一条记录，然后根据`step counter sensor`的当前步数相应的减小最后一条记录的`steps`值就可以了。


## 注意
在更改文件时，要注意缓存问题，否则更改无效。


无聊的人做的一点无聊、微小的工作
