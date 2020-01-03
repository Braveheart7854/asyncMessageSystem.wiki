# 通知消息标记为已读api

---

### url：###
     /api/msg/read
     
### 参数：###
    uid : int 用户id
    type : int 消息类型
    data : string 消息内容
    time : string 消息产生时间
### 发送方式：###
    post
    
### 返回：###
```json
{
    "code": 10000,
    "msg": "success",
    "data": {
        "data": "{\"type\":\"like\",\"like_id\":10902116,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https:\\/\\/wx.qlogo.cn\\/mmopen\\/vi_32\\/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg\\/132\",\"topic_id\":\"418927\",\"topic_title\":\"为什么总有睿智？\"}",
        "type": 1,
        "uid": 12163
    }
}
```