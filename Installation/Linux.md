## Linux编译源码
&emsp;&emsp;通过百度网盘下载docker镜像 [ubuntu22.04_mrpt2.10.0.tar.gz](https://pan.baidu.com/s/1ovYqQgK4MthDtVHz4nAYAQ) ，提取码为 **calm** 。
&emsp;&emsp;将ordbot仓库clone到本地。

```shell
git clone git@github.com:ordbot/litchi.git
```

&emsp;&emsp;将代码放到容器中。
&emsp;&emsp;在工程根目录执行以下指令构建并编译。

```
mkdir build
cd build
cmake ..
make
```

&emsp;&emsp;编译成功后执行指令运行工具。

```shell
./ordbot
```
