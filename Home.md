

扶农平台api文档
# 对象属性说明
## user（该表用于登录和身份认定）:
 1.  userId（用户id）;
 1.    userName（用户名）;
 1.     userPassword（用户密码）;
 1.     userStatus(用户状态): live （正常）
 1.                                         dead （被删除）
 1.                                         error （异常）
 1.     userType;（用户类型）:farmer (农户）
 1.                                         customer(顾客)
 1.                                         manager(地区级负责人)
 1.                                         represent(村镇级负责人)
 1.                                         root（超级管理员）
 1.   createTime（创造时间）;
 1.     updateTime（修改时间）;
## token（用于登录鉴权的第二种方法，header认证）
  1.tokenId;（*）
1.  token;（token值）
1.  tokenType;（用户身份类型）
1.  createTime;
1.  updateTime;
## customer（顾客表）
 1.   customerId;
1.    userId;（与user表userid对应）
1.   customerName;（顾客昵称）
1.     customerConf;（顾客简介）
1.     customerUrl;(顾客头像url，“可绑定：src”)
1. customerType;（顾客类型） shopper （基本顾客）
                            vip （企业认证顾客）
1.  customerGrade;（顾客积分）
1.  createTime;
1. updateTime;
