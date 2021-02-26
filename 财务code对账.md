上传excel<br>
`POST` `http://localhost:8080/admin/verify/uploadexcel`<br>
MultipartFile file(必选)<br>
*regionId(地区id，必选)<br>
<br>
下载excel<br>
`GET` `http://localhost:8080/admin/verify/down`<br>
bankDateStart(入账开始时间,可选:19/12/2020)<br>
bankDateEnd(入账结束时间,可选:19/12/2020)<br>
*regionId(地区id，可选)<br>
<br>
上传的数据count<br>
`GET` `http://localhost:8080/admin/verify/count`<br>
bankDateStart(入账开始时间,可选)<br>
bankDateEnd(入账结束时间,可选)<br>
*regionId(地区id，可选)<br>
<br>
上传的数据list<br>
`GET` `http://localhost:8080/admin/verify/list`<br>
bankDateStart(入账开始时间,可选)<br>
bankDateEnd(入账结束时间,可选)<br>
*regionId(地区id，可选)<br>
pageSize(每页显示行数,必选)<br>
pageNum(页数,必选)<br>
<br>
修改数据<br>
`POST` `http://localhost:8080/admin/verify/update`<br>
id:编号(必选)<br>
orderId:佣金订单编号(必选)<br>
<br>
获取分区列表<br>
`GET` `http://localhost:8080/admin/verify/regionlist`<br>
<br>
获取顾问列表<br>
`GET` `http://localhost:8080/admin/verify/adviserlist`<br>
id:地区编号(必选)<br>
<br>
获取对账code<br>
`GET` `http://localhost:8080/admin/verify/paymentcode`<br>
adviserId:顾问编号(必选)<br>
<br>
添加银行账号<br>
`POST` `http://localhost:8080/admin/verify/addbank`<br>
bank:银行名字(必选)<br>
bsb:银行bsb(必选)<br>
accountNo:账户(必选)<br>
simple:银行简称(必选)<br>
<br>
银行count<br>
`GET` `http://localhost:8080/admin/verify/bankcount`<br>
<br>
银行列表<br>
`GET` `http://localhost:8080/admin/verify/banklist`<br>
pageSize(每页显示行数,必选)<br>
pageNum(页数,必选)<br>
<br>
修改银行<br>
`POST` `http://localhost:8080/admin/verify/bankupdate`<br>
id：银行编号(必选)<br>
bank:银行名称(可选)<br>
bsb:银行bsb(可选)<br>
accountNo:银行账户(可选)<br>
simple:银行简称(可选)<br>
delete:是否删除:0:否;1:是(可选)<br>
<br>
修改分区银行<br>
`POST` `http://localhost:8080/admin/verify/updatefinancebankid`<br>
id:地区编号(必选)<br>
financeBankId:银行编号(必选)<br>
<br>
