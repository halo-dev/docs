```jsonc title="CategoryVo"
{
  "metadata": {
    "name": "string", // 唯一标识
    "labels": {
      "additionalProp1": "string",
    },
    "annotations": {
      "additionalProp1": "string",
    },
    "creationTimestamp": "2022-11-20T13:06:38.512Z", // 创建时间
  },
  "spec": {
    "displayName": "string", // 显示名称
    "slug": "string", // 别名，通常用于生成 status.permalink
    "description": "string", // 描述
    "cover": "string", // 封面图
    "template": "string", // 自定义渲染模板名称
    "postTemplate": "string", // 分类下文章的默认渲染模板名称
    "priority": 0, // 排序字段
    "parent": "string", // 父分类的 metadata.name，根分类为空
    "children": [
      // 已弃用，仅用于兼容旧数据，不再表示当前分类层级
      "string",
    ],
    "preventParentPostCascadeQuery": false, // 父分类查询文章时是否跳过此分类子树
    "hideFromList": false, // 是否在主题列表中隐藏此分类及其文章
  },
  "status": {
    "permalink": "string", // 固定链接
    "postCount": 0, // 此分类及所有子分类的文章总数
    "visiblePostCount": 0, // 此分类及所有子分类中已发布且公开的文章数
  },
  "postCount": 0, // 文章数量，取 status.visiblePostCount
}
```
