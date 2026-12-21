# Roxy 媒体模块

这是评论项目预留的 Maven 模块，没有实现文件上传、存储或转码。评论表保存的是 `module` 和 `resource_id`，不存媒体文件。字段定义见 [CommentMapper.xml](https://github.com/Shild-0040/comment/blob/main/Roxy-comment-orm/src/main/resources/mapper/CommentMapper.xml)。

[父 POM](pom.xml) 声明了五个子模块及其依赖版本。可在仓库根目录运行 `mvn validate` 检查聚合关系。
