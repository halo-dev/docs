```jsonc title="UserVo"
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
    "avatar": "string", // 头像链接
    "email": "string", // 邮箱地址
    "emailVerified": false, // 邮箱是否已验证
    "phone": "string", // 电话号码
    "bio": "string", // 描述
    "registeredAt": "2022-11-20T13:06:38.512Z", // 注册时间
    "twoFactorAuthEnabled": false, // 是否启用二次验证
    "disabled": false, // 是否禁用
    "loginHistoryLimit": 0, // 保留的登录历史条数上限
  },
  "status": {
    "permalink": "string", // 作者的文章归档页面链接
  },
}
```
