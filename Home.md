
***
扶农平台api文档
# 对象属性说明
## user（该表用于登录和身份认定）:
 1.  private int userId（用户id）;
 1.     private String userName（用户名）;
 1.     private String userPassword（用户密码）;
 1.     private String userStatus(用户状态): live （正常）
 1.                                         dead （被删除）
 1.                                         error （异常）
 1.     private String userType;（用户类型）:farmer (农户）
 1.                                         customer(顾客)
 1.                                         manager(地区级负责人)
 1.                                         represent(村镇级负责人)
 1.                                         root（超级管理员）
 1.     private String createTime（创造时间）;
 1.     private String updateTime（修改时间）;
## token（用于登录鉴权的第二种方法，header认证）
  1.  private int tokenId;（*）
1.     private String token;（token值）
1.     private String tokenType;（用户身份类型）
1.     private String createTime;
1.     private String updateTime;

