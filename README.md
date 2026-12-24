# aptss

`aptss` is a part of [Spark APP Store](https://gitee.com/spark-store-project/spark-store). aptss is used to provide GXDE package manage ability.

This package is provided in case some user don't wan't to use Spark APP Store but still need download accelerate. 

You can customize your apt-fast conf at `/etc/aptss/apt-fast.conf`.

在线配置由 aptss 以 root 身份下载到 `/var/lib/aptss/conf/apt-fast.conf`；
包内还附带一份默认配置 `/usr/share/aptss/apt-fast.conf`，在在线配置缺失时
作为兜底。读取时只会接受 root 所有、且组/其他用户不可写的普通文件。
下列顺序中，后加载的配置会覆盖先加载的同名变量；实际脚本还会校验文件属主/权限。

```bash

# 定义默认的配置文件列表（按加载顺序排列，后者覆盖前者）
CONFIG_FILES=(
    "/usr/share/aptss/apt-fast.conf"          # 包内默认配置
    "/var/lib/aptss/conf/apt-fast.conf"       # root 下载的在线配置
    "/etc/aptss/apt-fast.conf"                # 系统管理员覆盖
)


# 按顺序加载所有配置文件
for conf_file in "${CONFIG_FILES[@]}"; do
    if [ -e "$conf_file" ]; then
        source "$conf_file"
    fi
done


```

配置文件内容请参考 `/usr/share/aptss/apt-fast.conf`
