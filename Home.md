### 请仔细阅读以下页面

- [需要写进globalData的内容先在这里登记](https://github.com/KaltsitsPie/For-Her/wiki/globalData)

- [数据库](https://github.com/KaltsitsPie/For-Her/wiki/数据库相关)

- [登录&查看或修改用户信息](https://github.com/KaltsitsPie/For-Her/wiki/登录及用户信息相关接口)

- [查询及修改单个订单](https://github.com/KaltsitsPie/For-Her/wiki/订单相关)

- [用户的订单相关接口，已完工](https://github.com/KaltsitsPie/For-Her/wiki/订单相关-用户)

- [修理工的订单相关接口，已完工](https://github.com/KaltsitsPie/For-Her/wiki/订单相关-修理工)

- [评价相关接口](https://github.com/KaltsitsPie/For-Her/wiki/评价相关)

- [申诉相关接口](https://github.com/KaltsitsPie/For-Her/wiki/申诉相关)

### 注意事项

- 所有接口调用之前记得先判断全局数据`globalData`中`is_logged`是否为false，即用户是否已登录，未登录时弹窗提示用户登录，然后直接返回不要调用接口
- 拿到返回的object之后判断一下`errCode`字段是否为0，否的话是出错了，可以弹窗展示`errMsg`中的信息并提示重试
- 等待接口返回的过程中可以使用wx.showLoading等api与用户交互让她知道我们在努力了，别让她觉得页面卡死在那里体验不太好

- 完成一项工作，比如下单成功、接单成功、评价成功之后，可以调用wx.showToast等api展示操作成功

  ```js
  wx.showToast({
  	title: '成功',
  	icon: 'success',		
  	duration: 2000
  })
  ```
- 写了一些云函数内部的逻辑，不用管
  

### 调用示例

- 前端调用示例：

  ```js
  wx.cloud.callFunction({
    name: 'add_user-info',    /*云函数名字，不能重复*/
    data: {										/*输入数据，使用JSON格式*/
      "a": 1,
      "b": 2
    },
    success: res => {
      console.log(res)				/*接收后端返回数据*/
    },
    fail: err => {
      console.error('云函数[add_user-info]调用失败', err)	/*失败处理*/
    },
    complete: () => {
  
    }
  })
  ```

- 返回值res的含义：

  - 格式：JSON

  - res中的字段：

    | 字段名  | 类型   | 备注                                                         |
    | ------- | ------ | ------------------------------------------------------------ |
    | errCode | number | 错误码，值为0时表示无错误发生，不为0时参考errMsg             |
    | errMsg  | string | 错误信息，无错误发生时为空串，有错误时可以弹窗展示errMsg并提示重试 |
    | data    | Object | 返回的数据                                                   |

  - 示例：

    ```js
    {
    	"errCode": 0,
    	"errMsg": "",
    	"data": {
    		"a": 1
    	}
    }
    
    {
    	"errCode": 1,
    	"errMsg": "未传入相关参数"
    }
    ```

