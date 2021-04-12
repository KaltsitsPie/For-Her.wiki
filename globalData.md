**需要存在globalData里的信息先在这里登记！！**

| 字段名        | 类型    | 说明                                                       | 备注     |
| ------------- | ------- | ------------------------------------------------------------ | -------- |
| maintain_type | array   | ["管道疏通", "家电维修", "水电维修", "家电清洗", "门窗维修", "其他"] |          |
| is_logged     | boolean | 默认false                                                        | 是否登录 |
| openid         | string  | 登录前为空字符串                                      |微信用户唯一openid |
| type          | number  | 0管理员，1用户，2修理工                                      |          |
| nickName      | string  | 微信名                                                       |          |
| avatarUrl     | string  | 微信头像url                                                  |          |

