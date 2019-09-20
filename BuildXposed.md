[Build Xposed for Android-6.x Devices](./BuildXposed)

## 依赖项

- `android-sdk`
- `android-ndk-10e`
- `android-sdk/sources/android-23`（通过`sdkmanager`下载）
- `aosp`（提前需要make一次源码）
- `gralde`（可能需要的依赖项，如果需要请前往官网下载最新版）





## 编译`XposedBridge.jar`

编译时请使用一个新的shell

clone `XposedTools`和`XposedBridge`

```bash
cd /aosp
git clone https://github.com/rovo89/XposedTools.git
cd XposedTools
mkdir out
cd out
git clone https://github.com/rovo89/XposedBridge.git
```

`XposedTools`目录下创建`build.conf`

```bash
cd /aosp/XposedTools
cat build.conf.sample > build.conf
```

修改`build.conf`

```ini
 [General]
 outdir = /aosp/XposedTools/out
 javadir = /aosp/XposedTools/out/XposedBridge
```

在`XposedBridge`目录下创建`local.properties`文件并添加以下内容：

```ini
sdk.dir=/opt/android_sdk
ndk.dir=/opt/ndk-r10e
```

配置JDK1.8x

``` bash
export PATH=/opt/jdk1.8.0_211/bin:$PATH
```

编译

```bash
cd /aosp/XposedTools
./build.pl -a java
```

最终编译结果将存放在：`/aosp/XposedTools/out/java/XposedBridge.jar`



## 编译`Xposed.zip`

clone `Xposed`

```bash
cd /aosp
make clean
rm -rf art
git clone -b xposed-marshmallow https://github.com/rovo89/android_art.git art
cd frameworks/base/cmds
git clone https://github.com/rovo89/Xposed.git xposed
```

copy `local_manifests`

```bash
cp -r /aosp/XposedTools/local_manifests /aosp/.repo/local_manifests
```

修改`build.conf`

```ini
[AospDir]
23 = /aosp
```

配置OpenJDK1.7

编译

```bash
cd /aosp/XposedTools
./build.pl -t arm64:23
```



## 定制Xposed

### 定制XposedBridge

修改类名

```
sed -i "s/de.robv.android.xposed/xpd/g" `grep -rl "de\.robv\.android\.xposed" .`
```

