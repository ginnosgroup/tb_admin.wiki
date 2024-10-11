### 文案Tag接口说明:
创建文案Tag:<br/>
`curl -X POST -d 'name=测试&colour=12345678' "http://45.77.232.197:8080/admin/officialTag/addOfficialTag"`
name:Tag名称(必填)<br/>
colour:颜色编码(必填,最大8位)<br/>
<br/>
修改文案Tag:<br/>
`curl -X POST -d 'name=测试&colour=12345678' "http://45.77.232.197:8080/admin/officialTag/updateOfficialTag"`
id:Tag编号(必填)<br/>
name:Tag名称<br/>
colour:颜色编码<br/>
<br/>
查询列表:<br/>
`http://45.77.232.197:8080/admin/officialTag/list`<br/>
name:文案名字<br/>
*regionId:文案地区id<br/>
*gradeId:文案等级id<br/>
<br/>
删除文案Tag:<br/>
`http://45.77.232.197:8080/admin/officialTag/deleteOfficialTag?id=1`<br/>
id:编号(必填)<br/>
<br/>
<hr/>
<br/>
服务订单添加Tag:<br/>
`curl -X POST -d 'id=1&serviceOrderId=1' "http://45.77.232.197:8080/admin/officialTag/addServiceOrderOfficialTag"`<br/>
id:Tag编号(必填)<br/>
serviceOrderId:服务订单编号(必填)<br/>
<br/>
服务订单修改Tag:<br/>
`curl -X POST -d 'id=1&serviceOrderId=1' "http://45.77.232.197:8080/admin/officialTag/updateServiceOrderOfficialTag"`<br/>
id:Tag编号(必填)<br/>
serviceOrderId:服务订单编号(必填)<br/>
<br/>
服务订单删除Tag:<br/>
`http://45.77.232.197:8080/admin/officialTag/deleteServiceOrderOfficialTagById?id=1&serviceOrderId=1`<br/>
id:Tag编号(必填)<br/>
serviceOrderId:服务订单编号(必填)<br/>
<br/>