```jsonc title="CommentVo"
{
  "metadata": {
    "name": "string", // 唯一标识
    "labels": {
      "additionalProp1": "string",
    },
    "annotations": {
      "additionalProp1": "string",
    },
    "creationTimestamp": "2022-11-20T12:16:19.788Z", // 创建时间
  },
  "spec": {
    "raw": "string", // 原始文本，一般用于给编辑器使用
    "content": "string", // 最终渲染的文本
    "owner": {
      // 创建者关联
      "kind": "string",
      "name": "", // 公开查询中已脱敏
      "displayName": "string",
      "annotations": {
        "additionalProp1": "string",
        "email-hash": "string", // 邮箱的 SHA-256，仅在邮箱存在时提供
      },
    },
    "userAgent": "string", // 评论者 UserAgent 信息
    "ipAddress": "", // 公开查询中已脱敏
    "approvedTime": "2022-11-20T12:16:19.788Z", // 审核通过时间
    "creationTime": "2022-11-20T12:16:19.788Z", // 创建时间，未设置时取 metadata.creationTimestamp
    "priority": 0, // 排序字段
    "top": false, // 是否置顶
    "allowNotification": true, // 是否允许通知
    "approved": false,
    "hidden": false,
    "subjectRef": {
      // 引用关联，比如文章、自定义页面
      "group": "string",
      "version": "string",
      "kind": "string",
      "name": "string",
    },
    "lastReadTime": "2022-11-20T12:16:19.788Z",
  },
  "status": {
    "lastReplyTime": "2022-11-20T12:16:19.788Z",
    "replyCount": 0, // 回复总数，包含未公开回复
    "visibleReplyCount": 0, // 已审核且未隐藏的公开回复数
    "pendingReplyCount": 0, // 待审核的回复数
    "unreadReplyCount": 0,
    "hasNewReply": true, // 是否有新回复
  },
  "owner": {
    // 创建者信息
    "kind": "string",
    "name": null, // 公开查询中已脱敏
    "displayName": "string",
    "avatar": "string",
    "email": null, // 公开查询中已脱敏
  },
  "stats": {
    "upvote": 0, // 点赞数量
  },
  "permalink": "string", // 评论的页面链接，自 Halo 2.28.0 起可用
}
```
