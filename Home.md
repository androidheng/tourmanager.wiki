## 除了layui需要的固定格式,  
## 其余接口都返回固定格式;  
## {
## "success": true,//为true,代表成功,  
## "message": "",//弹框信息  
## "data": null //返回数据  
## }  
## 公共的图片或者文件上传接口:  
url:<%=basePath%>/upload  
返回结果中有文件路径,需要前台接收了保存起来，和对应的添加接口一起以json的形式传(只单图上传,不考虑多图)  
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
## 发布信息者相关接口:  
### 目的地列表:  
url:<%=basePath%>strategy/search?citytype=?&key=?&status=?&page=?&limit=?  
参数说明:除page和limit为必须,其它参数都为可选 citytype和key(citytype为下拉列表固定 0国内,1 国外),status(0未审核,1已审核)  
### 增加或者更改目的地:  
url:<%=basePath%>strategy/addOrUpdate  
参数(json格式):{"city":"","logo","","citytype":"","startage":"","endage":"","content":"","introduction":""}  
参数说明:city:城市名称,citytype(下拉列表固定 0国内,1 国外)，logo:上传图片后台返回的路径,startage和endage代表年龄范围,  
        introduction:城市简介(textarea就行),content:攻略(富文本)  id(修改有,添加无)  修改只能修改status为0的
### 目的地删除  
url:<%=basePath%>strategy/delete  
参数(json格式):{"id":""}  
接口说明:发布信息者只能删除status为0的  
###景点(包含门票)管理： 
### 增加或者修改
url:<%=basePath%>attractions/addOrUpdate  
参数(json格式):{"cityid":"","logo","","describe":"","price":"","attrname":""}  
参数说明:cityid:(城市下拉列表,url:<%=basePath%>strategy/findAll 参数json{"status":"1"} )，logo:上传图片后台返回的路径,attrname,景点名称,describe:景点介绍(textarea标签就可),price:门票价格  id(修改有,添加无)  
### 景点列表:  
url:<%=basePath%>attractions/search?key=?&page=?&limit=?  
参数说明:key(可选) 景点名称  
### 景点删除  
url:<%=basePath%>attractions/delete  
参数(json格式):{"id":""}  
### 审核信息者相关接口:  
基本和发布信息者一样,修改和删除不用考虑status,目的地列表最后有个详情,点击弹出框内容是攻略最下方有两个按钮,审核通过(status:-1)和
不通过(status:1),都是通过addOrUpdate接口操作只需id和status两个参数即可  
## 管理用户者相关接口:
### 用户列表:  
url:<%=basePath%>user/search?key=?&page=?&limit=?  
key(可选)用户名  
### 评论列表:  
url:<%=basePath%>user/search?key=?&page=?&limit=?  
参数说明 key(可选) 景点名称  
### 反馈列表:
url:<%=basePath%>feedback/search?key=?&page=?&limit=?  
参数说明 key(可选) 用户名称  
### 消息列表: 
url:<%=basePath%>message/search?key=?&page=?&limit=?  
参数说明 key(可选)  
### 添加或者修改  
url:<%=basePath%>message/addOrUpdate
参数(josn):{"content":""} 修改有id,添加无
### 删除
url:<%=basePath%>message/delete
参数(josn):{"id":""}




