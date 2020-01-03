# 通知消息列表api

---

### url：###
     /api/msg/list
     
### 参数：###
    uid : int 用户id
    type : int 消息类型
    
### 发送方式：###
    get
    
### 返回：###
```json
{
    "code": 10000,
    "msg": "success",
    "data": {
        "list": [
            {
                "id": 609,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":10902116,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https:\\/\\/wx.qlogo.cn\\/mmopen\\/vi_32\\/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg\\/132\",\"topic_id\":\"418927\",\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2020-01-02T15:51:06+08:00"
            },
            {
                "id": 608,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":10902116,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https:\\/\\/wx.qlogo.cn\\/mmopen\\/vi_32\\/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg\\/132\",\"topic_id\":\"418927\",\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2020-01-02T15:48:54+08:00"
            },
            {
                "id": 604,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":10902116,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https:\\/\\/wx.qlogo.cn\\/mmopen\\/vi_32\\/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg\\/132\",\"topic_id\":\"418927\",\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2019-12-30T17:54:24+08:00"
            },
            {
                "id": 605,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":10902116,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https:\\/\\/wx.qlogo.cn\\/mmopen\\/vi_32\\/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg\\/132\",\"topic_id\":\"418927\",\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2019-12-30T17:54:24+08:00"
            },
            {
                "id": 606,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":10902116,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https:\\/\\/wx.qlogo.cn\\/mmopen\\/vi_32\\/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg\\/132\",\"topic_id\":\"418927\",\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2019-12-30T17:54:24+08:00"
            },
            {
                "id": 607,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":10902116,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https:\\/\\/wx.qlogo.cn\\/mmopen\\/vi_32\\/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg\\/132\",\"topic_id\":\"418927\",\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2019-12-30T17:54:24+08:00"
            },
            {
                "id": 598,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":7107370876649493728,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https://wx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg/132\",\"topic_id\":418927,\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2019-12-27T17:26:47+08:00"
            },
            {
                "id": 599,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":177602921920635034,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https://wx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg/132\",\"topic_id\":418927,\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2019-12-27T17:26:47+08:00"
            },
            {
                "id": 600,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":871884788854446842,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https://wx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg/132\",\"topic_id\":418927,\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2019-12-27T17:26:47+08:00"
            },
            {
                "id": 601,
                "type": 1,
                "data": "{\"type\":\"like\",\"like_id\":1622509745895258346,\"user_id\":99812,\"user_name\":\"Alminos\",\"user_avatar\":\"https://wx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTL64mJQRBib6xDzHndBSVCzvRIGyxrYc0rxzo3ezdjAYibGribuytDVjyKfk7ib27ibr0HTZwnQhZKzxRg/132\",\"topic_id\":418927,\"topic_title\":\"为什么总有睿智？\"}",
                "status": 0,
                "updated_at": "2019-12-27T17:26:47+08:00"
            }
        ],
        "unread": 608
    }
}
```
### 解释说明：###
    id: 消息id
    type: 消息类型
    data: 消息内容
    status: 是否已读  0:未读  1:已读
    updated_at: 更新时间