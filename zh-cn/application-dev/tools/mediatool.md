# mediatool工具

<!--Kit: Media Library Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @yixiaoff-->
<!--Designer: @liweilu1-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->

mediatool（媒体库资源访问工具）是一个轻量级的命令行工具集合，为系统自带工具，不需要安装，内置在/bin文件夹中，开发者可以通过mediatool操作媒体库资源。

## 前置条件

- 正常连接设备。
- 系统设置中开启开发者模式。
- 使用hdc shell进入命令行执行模式。

## 导入命令（mediatool send）

```shell
mediatool send <file-or-dir-path> [-ts] [-tas] [-rf] [-urf] [-im]
```

该命令能够将`<file-or-dir-path>`指定的设备本地文件导入到媒体库。`<file-or-dir-path>`为设备上的文件路径或文件夹路径，需指定有权限访问的路径。

- 若`<file-or-dir-path>`为文件路径，导入媒体库支持的文件类型，仅支持图片、视频、音频，指定不支持的文件类型会报错。

- 若`<file-or-dir-path>`为文件夹路径，会导入该文件夹下所有支持的媒体文件，文件夹下存在不支持的文件类型时，命令会报错并终止。

| 选项               | 说明             |
| ---- | --------------- |
| -ts | 导入时同步生成缩略图。 |
| -tas | 导入时异步生成缩略图。 |
| -rf | 导入成功后删除源文件。 |
| -urf | 导入成功后保留源文件。 |
| -im | 识别文件夹中的动态照片并导入。只能搭配文件夹路径使用，且只识别文件夹第一层下的文件，不识别子文件夹中文件，指定文件路径会报错。 |

> **说明：**
>
> 若命令未指定可选参数，则默认使用 [-tas] 和 [-rf]。

**-im命令使用约束：**

文件夹内文件名相同（不含扩展名，区分大小写）的一张图片和一个视频会被作为动态照片素材，满足以下条件时配对导入为一条动态照片资产：

* 图片格式为jpeg、heif或heic，且文件内容可被正常解码。
* 视频格式为mp4，时长大于0且不超过10秒。

同一文件名存在多张候选图片或多个候选视频时，按文件名顺序选择首个满足条件的组合配对，每个文件名最多导入一条动态照片，未选中的文件按普通资产导入。

配对成功后，图片会作为动态照片资产导入，命令打印该动态照片的URI，配对的视频作为动态照片的一部分保存，不再作为普通视频资产单独导入。参与配对但内容无法解码的图片导入失败，命令打印失败信息，且不会回退为普通图片导入，其源文件也不会被删除。

**打印结果：**

单个文件导入成功时，仅打印导入资产的URI。

```shell
# 导入单个文件
> mediatool send /data/local/tmp/MyImage.jpg
file://media/Photo/2/IMG_0000000000_001/MyImage.jpg
```

多个文件导入成功时，逐行打印每个导入资产的URI，结尾打印`[SUCCESS] send N and M is successful.`，其中N为待导入的文件总数，M为导入成功的文件数。

```shell
# 导入文件夹下所有支持的媒体文件
> mediatool send /data/local/tmp/media
file://media/Photo/2/IMG_0000000000_001/MyImage.jpg
file://media/Photo/3/VID_0000000000_001/MyVideo.mp4
[SUCCESS] send 2 and 2 is successful.
```

## 导出命令（mediatool recv）

```shell
mediatool recv <media-target> <dest-path>
```

该命令能够将`<media-target>`指定的媒体库资源的源文件内容导出到`<dest-path>`指定的设备路径下。

`<media-target>`可以为以下两种形式：

* 系统媒体目录下的文件路径。可通过[列举命令（mediatool ls -l）](#列举命令mediatool-ls--l)获取，不支持指定文件夹路径。
* 媒体库uri。（参考[媒体库uri介绍/获取方式](#媒体库uri介绍获取方式)）

如果`<media-target>`指定文件路径，只支持以下几种路径，以下几种路径存在映射关系，访问的目录相同，均访问当前用户的系统媒体目录。

* /storage/media/local/files/Photo 及以下的文件路径。
* /storage/media/\<uid\>/local/files/Photo 及以下的文件路径。\<uid\>必须为当前用户的id，否则报错路径不合法。

`<dest-path>`为待创建文件路径或者文件夹路径。若为文件夹路径则会导出到该文件夹下，文件保留媒体库中的名字。当`<dest-path>`指定待创建文件路径时，不能是已经存在文件的路径。<!--Del-->`<dest-path>`需要指定有权限访问的路径。<!--DelEnd--><!--RP1--><!--RP1End-->

文件导出成功后会打印导出文件的路径。

将`<media-target>`指定为`all`则能够将所有媒体库资源的源文件导出。当`<media-target>`为`all`时，`<dest-path>`必须为文件夹路径。

该命令无法导出隐藏相册内的媒体资产。

**使用示例：**

```shell
# 使用uri将对应媒体资源导出
> mediatool recv file://media/Photo/3 /data/local/tmp/out.jpg
Table Name: Photos
/data/local/tmp/out.jpg

# 使用路径将对应媒体资源导出
> mediatool recv /storage/media/local/files/Photo/16/IMG_1748435796_000.jpg /data/local/tmp/out.jpg
Table Name: Photos
/data/local/tmp/out.jpg

# 导出所有媒体资源文件
> mkdir /data/local/tmp/outmedia
> mediatool recv all /data/local/tmp/outmedia
Table Name: Photos
/data/local/tmp/outmedia/IMG_20250528_203454.jpg
/data/local/tmp/outmedia/IMG_20250528_221028.jpg
/data/local/tmp/outmedia/IMG_20250528_221851.jpg
/data/local/tmp/outmedia/IMG_20250528_221930.jpg
/data/local/tmp/outmedia/IMG_20250528_221944.jpg
...

Table Name: Audios
```

## 删除命令（mediatool delete）

```shell
mediatool delete <resource-uri>
```

该命令能够删除`<resource-uri>`指定uri的媒体库资源。被删除的资源无法恢复，请谨慎执行。

媒体库资源uri的获取可参考[媒体库uri介绍/获取方式](#媒体库uri介绍获取方式)。

将`<resource-uri>`指定为`all`则指定删除所有媒体库资源，并重置媒体库的所有数据。

**使用示例：**

```shell
> mediatool delete file://media/Photo/3
[SUCCESS] delete success.

> mediatool delete all # delete all 执行成功不会有任何打印
```

## 查询命令（mediatool query）

```shell
mediatool query <display-name> [-p] [-u]
```

该命令能够查询出所有图库中显示名字为`<display-name>`的媒体库资源，返回资源源文件真实路径或媒体资源uri。默认返回源文件真实路径。

该命令无法查询出隐藏相册内的媒体资产。

| 选项               | 说明             |
| ---- |--------------- |
| -p | 返回媒体资源源文件在设备中的真实路径（默认）。 |
| -u | 返回媒体资源uri。不能与-p选项同时使用。 |

**使用示例：**

```shell
# 所查询媒体资源存在
> mediatool query MyImage.jpg
find 1 result:
path
/storage/cloud/100/files/Photo/2/IMG_1721381297_001.jpg

# 所查询媒体资源不存在
> mediatool query non_exist.jpg
find 0 result

# 查询的名字格式不正确
> mediatool query IMG_001
find 0 result
The displayName format is not correct!

# 查询媒体资源源文件路径
> mediatool query MyImage.jpg -p
find 1 result:
path
/storage/cloud/100/files/Photo/2/IMG_1721381297_001.jpg

# 查询媒体资源uri
> mediatool query MyImage.jpg -u
find 1 result:
uri
"file://media/Photo/2/IMG_0000000000_001/MyImage.jpg"
```

## 列举命令（mediatool ls -l）

```shell
mediatool ls -l <media-path>
```

列举出`<media-path>`所指定的系统媒体路径下的所有文件。效果类似文件系统`ls -l`。

`<media-path>`只支持以下几种路径，以下几种路径存在映射关系，访问的目录相同，均访问当前用户的系统媒体目录：

* /storage/media/local/files/Photo 及以下的路径。
* /storage/media/\<uid\>/local/files/Photo 及以下的路径。\<uid\>必须为当前用户的id，否则报错路径不合法。

`-l`为强制选项。不指定`-l`选项命令会报错。

该命令不可见用户隐藏相册内的媒体资产。

**使用示例：**

```shell
> mediatool ls -l /storage/media/local/files/Photo
drwxrwx--x 2 user_data_rw user_data_rw 3440 2025-05-29 05:45 16
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 05:45 1
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 11:15 2
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 05:56 3
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 05:56 4
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 11:21 5
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 11:59 6
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 05:57 7
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 05:59 8
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 06:00 9
```

## 导出特定媒体库资产

示例导出图库中名字叫MyImage的jpg图片：

```shell
> hdc shell mediatool query -u MyImage.jpg
find 1 result
uri
"file://media/Photo/1/IMG_1743078145_000/MyImage.jpg"

> hdc shell mediatool recv file://media/Photo/1 /data/local/tmp/out.jpg
Table Name: Photos
/data/local/tmp/out.jpg

> hdc file recv /data/local/tmp/out.jpg .
FileTransfer finish, Size:10015455, File count = 1, time:679ms rate:14750.30kB/s
```

示例根据媒体文件路径导出媒体库资产：

```shell
> hdc shell mediatool ls -l /storage/media/local/files/Photo
drwxrwx--x 2 user_data_rw user_data_rw 3440 2025-05-29 05:45 16
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 05:45 1
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 11:15 2
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 05:56 3
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 05:56 4
drwxrwx--x 2 user_data_rw user_data_rw 0 2025-05-29 11:21 5

> hdc shell mediatool ls -l /storage/media/local/files/Photo/16
-rw-rw---- 1 user_data_rw user_data_rw 6107481 2025-05-28 20:34 IMG_1748435794_000.jpg
-rw-rw---- 1 user_data_rw user_data_rw 839323 2025-05-28 23:06 IMG_1748444892_016.jpg
-rw-rw---- 1 user_data_rw user_data_rw 9614937 2025-05-28 23:41 IMG_1748446677_032.jpg
-rw-rw---- 1 user_data_rw user_data_rw 3004885 2025-05-29 00:43 IMG_1748450699_048.jpg
-rw-rw---- 1 user_data_rw user_data_rw 1915961 2025-05-29 01:18 IMG_1748452814_064.jpg
-rw-rw---- 1 user_data_rw user_data_rw 13078 2025-05-29 02:41 IMG_1748457806_080.jpeg

> hdc shell mediatool recv /storage/media/local/files/Photo/16/IMG_1748435794_000.jpg /data/local/tmp/out.jpg
Table Name: Photos
/data/local/tmp/out.jpg

> hdc file recv /data/local/tmp/out.jpg .
FileTransfer finish, Size:10015455, File count = 1, time:679ms rate:14750.30kB/s
```

## 导入媒体库资产

示例：将图片导入设备媒体库。

```shell
> hdc file send MyImage.jpg /data/local/tmp/
FileTransfer finish, Size:10015455, File count = 1, time:679ms rate:14750.30kB/s

> hdc shell mediatool send /data/local/tmp/MyImage.jpg
file://media/Photo/2/IMG_0000000000_001/MyImage.jpg
```

示例：将一组动态照片素材（文件名不含扩展名相同的图片和视频）导入设备媒体库。

```shell
> hdc file send MyImage.jpg /data/local/tmp/movingphoto/
FileTransfer finish, Size:10015455, File count = 1, time:679ms rate:14750.30kB/s

> hdc file send MyImage.mp4 /data/local/tmp/movingphoto/
FileTransfer finish, Size:2629068, File count = 1, time:96ms rate:27313.63kB/s

> hdc shell mediatool send /data/local/tmp/movingphoto -im
file://media/Photo/2/IMG_0000000000_001/MyImage.jpg
```

## 导出所有媒体库资产

```shell
> hdc shell mkdir /data/local/tmp/media
> hdc shell mediatool recv all /data/local/tmp/media
Table Name: Photos
/data/local/tmp/media/MyImage.jpg

Table Name: Audios

> hdc shell tar -cvf /data/local/tmp/media.tar /data/local/tmp/media/*
removing leading '/' from member names
data/local/tmp/media/MyImage.jpg

> hdc file recv /data/local/tmp/media.tar .
FileTransfer finish, Size:10017280, File count = 1, time:664ms rate:15086.27kB/s
```

## 删除特定媒体库资产

示例：删除图库中名字叫MyImage的jpg图片。

```shell
> hdc shell mediatool query -u MyImage.jpg
find 1 result
uri
"file://media/Photo/1/IMG_1743078145_000/MyImage.jpg"

> hdc shell mediatool delete file://media/Photo/1/IMG_1743078145_000/MyImage.jpg
[SUCCESS] delete success.
```

## 彻底重置媒体库数据库

```shell
> hdc shell mediatool delete all
```

## 媒体库uri介绍/获取方式

uri是媒体库资产的唯一标识符。mediatool使用uri来判断需要操作的媒体资产对象。

可使用以下方式获取uri：

* mediatool query加上-u的选项可以返回对应媒体资产的URI。需要输入对应资产的显示名，即在图库中展示的名字带后缀名。

媒体库uri可以用于mediatool recv命令导出特定媒体库资产，也可以用于mediatool delete删除特定媒体库资产。

uri样例：`file://media/Photo/1/IMG_1743078145_000/MyImage.jpg`。

在mediatool操作中，需要使用以上uri时，无论使用`file://media/Photo/1/IMG_1743078145_000/MyImage.jpg`还是`file://media/Photo/1`都能够正确地定位到目标资产。


