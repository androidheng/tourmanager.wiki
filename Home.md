## 除了layui需要的固定格式,  
## 其余接口都返回固定格式;  
## {
## "success": true,//为true,代表成功,  
## "message": "",//弹框信息  
## "data": null //返回数据  
## }  
### 后台登录接口:  
url:<%=basePath%>admin/login  
参数(json格式):{"username":"","password":"","usertype":""}  
参数说明:usertype(0:管理员,1:用户管理者,2:发布信息者,3:审核信息者)以下拉列表的形式显示(数据固定)  
## 管理员操作相关接口:  
### 管理员登陆以后展示的用户列表:  
url:<%=basePath%>admin/search?usertype=?&key=?&page=?&limit=?  
参数说明:usertype和key为可选择参数(usertype为下拉列表，数据固定)  
### 添加或者修改  
url:<%=basePath%>admin/addOrUpdate  
参数(json格式):{"username":"","password":"","usertype":"","id":""}  
参数说明:usertype(1:用户管理者,2:发布信息者,3:审核信息者)以下拉列表的形式显示(数据固定) 管理员不需要添加,只有一个  
        id:修改有,添加无  
### 删除  
url:<%=basePath%>admin/delete  
参数(json格式):{"id":""}  
### 数据统计:(暂时先不写,后面有数据了再写,就是一个查询而已)  




