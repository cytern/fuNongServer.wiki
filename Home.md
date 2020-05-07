api介绍文档
### 服务器地址
http://62.234.29.109:2010

### 跨域协定：本地localhost：8080

### 登录 :》 post
      login/loginEveryOne
### 提供：
userName pawword

[登录流程](https://github.com/cytern/fuNongServer/wiki/%E7%99%BB%E5%BD%95%E6%B5%81%E7%A8%8B)

***
### 商品管理

获取商品列表 :>get 

      *  everyOne/getGood/{pageIndex}     【pageindex为页码数从 1-n】

获取商品列表页码数 :> get

     *   everyOne/getGoodPage   

获取商品详细信息 :>get

      everyOne/getGoodDetail/{goodId}  


按类型获取商品列表分页：》 get

      everyOne/getTypeGood/{pageIndex}/{type}

【ps：如果使用elui分页器，务必设定:page-size="1"
 :total="maxPage"
page-size 为一页的容量大小，maxpage为总条目数，因我返回值已经是页码，所以设置size为1
】

按类型获取推荐商品：》get

       everyOne/getAdviceGood/{type}

获取全部推荐商品：》get

       everyOne/getALLAdvice

获取全部商品类型：》get
 
       everyOne/getTypes

判断商品名是否重复：》get

       represent/canUserGoodName/{goodName}

          
[文件上传下载](https://github.com/cytern/fuNongServer/wiki/%E6%96%87%E4%BB%B6%E4%B8%8A%E4%BC%A0%E4%B8%8B%E8%BD%BD)

[订单](https://github.com/cytern/fuNongServer/wiki/%E8%AE%A2%E5%8D%95)