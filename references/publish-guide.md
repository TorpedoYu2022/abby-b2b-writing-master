# 公众号发布指南

## 前置配置

微信公众号信息存储在 `config/email.json` → `wechat_mp`：
- appId
- appSecret

## 发布流程

### 1. 获取 Access Token

```
GET https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid={appId}&secret={appSecret}
```

### 2. 上传封面图（永久素材）

```
POST https://api.weixin.qq.com/cgi-bin/material/add_material?access_token={token}&type=image
Body: multipart/form-data, field "media" = 封面图PNG
→ 返回 media_id（thumb_media_id）
```

### 3. 上传内容图

```
POST https://api.weixin.qq.com/cgi-bin/media/uploadimg?access_token={token}
Body: multipart/form-data, field "media" = 内容图PNG
→ 返回 url（微信CDN URL）
```

### 4. 构建草稿 HTML

- 配图使用微信返回的URL（不是本地路径）
- CSS用内联样式
- 字体15px，行高2.0
- 二级标题左侧橙色竖线
- 重点句橙色加粗

### 5. 创建草稿

```
POST https://api.weixin.qq.com/cgi-bin/draft/add?access_token={token}
Content-Type: application/json; charset=utf-8
Body: {
  "articles": [{
    "title": "文章标题",
    "author": "于雷",
    "digest": "文章摘要",
    "content": "HTML内容",
    "thumb_media_id": "封面图media_id",
    "need_open_comment": 1,
    "only_fans_can_comment": 0
  }]
}
```

## ⚠️ 血泪教训

| 陷阱 | 说明 | 解决方案 |
|------|------|----------|
| Unicode转义 | JSON默认ensure_ascii=True会把中文变\uXXXX | `ensure_ascii=False` + `.encode('utf-8')` |
| 漏配图 | 封面图单独上传，内容图要逐一上传 | 检查所有图片URL是否在HTML中 |
| 图片格式 | 微信会把PNG转成JPEG | 不影响使用，但文件名注意 |
| 草稿更新 | API不支持更新草稿 | 只能删除旧草稿重新创建 |

## Python 关键代码

```python
import json, requests

# 1. Token
token_url = f"https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid={appId}&secret={appSecret}"
access_token = requests.get(token_url).json()['access_token']

# 2. 上传封面
cover_url = f"https://api.weixin.qq.com/cgi-bin/material/add_material?access_token={access_token}&type=image"
r = requests.post(cover_url, files={'media': ('cover.png', open('cover.png','rb'))})
thumb_media_id = r.json()['media_id']

# 3. 上传内容图
img_url = f"https://api.weixin.qq.com/cgi-bin/media/uploadimg?access_token={access_token}"
r = requests.post(img_url, files={'media': ('img.png', open('img.png','rb'))})
wx_url = r.json()['url']

# 4. 创建草稿
draft_url = f"https://api.weixin.qq.com/cgi-bin/draft/add?access_token={access_token}"
payload = {"articles": [{"title": "...", "content": html, "thumb_media_id": thumb_media_id}]}
body = json.dumps(payload, ensure_ascii=False).encode('utf-8')  # 关键！
r = requests.post(draft_url, data=body, headers={'Content-Type': 'application/json; charset=utf-8'})
```
