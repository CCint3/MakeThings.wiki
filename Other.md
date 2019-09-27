一些杂项



## Windows注册表

`{078759d3-423b-48ad-ab6a-5638c2884dbe}`：删除后将无法重命名文件



## ELF

### Python 解析 ELF

```bash
pip install pyelftools
```



## grep

`-n` 显示行号并高亮匹配

`-i` 忽略大小写

`-r` 递归方式搜索所有文件

`-l` 仅显示匹配到的文件名称

`--include=FILE_PATTERN` 只搜索匹配到`FILE_PATTERN`的文件；

`FILE_PATTERN` *.{smali,xml} 或 *.smali



## sed

批量修改字符串

匹配当前目录及子目录下的所有常规文件，并将字符串`de.robv.android.`修改为空字符串

```bash
sed -i "s/de.robv.android.//g" `find -type f`
```



修改grep匹配到的文件

```bash
sed -i "s/de.robv.android.//g" `grep -rl "package .*;" .`
```





## LLDB

列出可用的平台插件

```
(lldb) platform list
```

选择一个可用的平台插件

```
(lldb) platform select remote-android
```

连接到指定设备名称的指定端口上，该端口一定是lldb-server所监听的端口

```
(lldb) platform connect connect://0dfa1ebb43e6f28d:12345
```

设置lldb的工作目录

```
(lldb) platform settings -w /data/local/tmp
```

查看当前平台的状态：平台插件；系统架构；内核版本；主机名称；连接是否正常；工作目录

```
(lldb) platform status
```

指定一个对应平台的可执行文件的绝对路径，将上传这个可执行文件到工作目录中，接下来将会调试启动它。

```
(lldb) file "D:\TestSignal\app\src\main\cpp\signal_test"
```

指定一个断点，位于_start的第一行代码

```
(lldb) b _start
```



## CERT.RSA 转 PEM

```bash
openssl pkcs7 -in cert.RSA -inform DER -print_certs -out cert.pem
```

## show so export symbol
查看 so 的导出符号：

```bash
objdump -T <xxx.so>
```
or
```bash
nm <xxx.so>
```

## un gcc name mangling
反命名粉碎：

```bash
c++filt <mangled names>
```

## fucking trick to resolve "UnicodeDecodeError" on python

解决 UnicodeDecodeError 的奇技淫巧:

```python
"".join(map(chr, bytes_data))  # tested on python3
```

