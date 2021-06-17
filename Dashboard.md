统计用户数量:<br/>
`http://localhost:8080/admin/user/count`<br/>
<br/>
统计本月用户数量:<br/>
`http://localhost:8080/admin/user/countMonth`<br/>
<br/>
统计本月预计佣金:<br/>
`http://localhost:8080/admin/dashboard/getMonthExpectAmount`<br/>
<br/>
统计本月待申请月奖订单:<br/>
`http://localhost:8080/admin/dashboard/listThisMonthCommissionOrder`<br/>
<br/>
查询待提醒列表:<br/>
`http://localhost:8080/admin/remind/listByDate?date=1506457105277`<br/>
date:时间参数(列出该时间之前的所有待提醒记录,必填)<br/>
adviserId:顾问编号(可选,默认为当前登录的顾问)<br/>
<br/>
删除提醒:<br/>
`http://localhost:8080/admin/remind/delete?id=1000000`<br/>
id:提醒记录编号(必填)<br/>
<br/>
待收佣学生列表:<br/>
`http://localhost:8080/admin/school_brokerage_sa/listByDashboard?pageNum=0&pageSize=10`<br/>
pageNum:页码(必填)<br/>
pageSize:每页显示行数(必填)<br/>
<br/>
通过SchoolBrokerageSaId删除提醒(不再就读):<br/>
`http://localhost:8080/admin/remind/deleteRemindBySchoolBrokerageSaId?schoolBrokerageSaId=1000000`<br/>
schoolBrokerageSaId:SchoolBrokerageSaId(必填)<br/>
<br/>
<hr/>
创建(签证类)提醒:<br/>
`curl -X POST -d 'remindDate=1506457105277&visaId=1' "http://localhost:8080/admin/visaRemind/add"`<br/>
<br/>
查询(签证类)待提醒列表:<br/>
`http://localhost:8080/admin/visaRemind/listByDate?date=1516457105277`<br/>
date:时间参数(列出该时间之前的所有待提醒记录,必填)<br/>
adviserId:顾问编号(可选,默认为当前登录的顾问)<br/>
<br/>
通过VisaId删除提醒:<br/>
`http://localhost:8080/admin/visaRemind/deleteRemindByVisaId?visaId=1`<br/>
visaId:visaId(必填)<br/>
<br/>
创建(提前扣佣类)提醒:<br/>
`curl -X POST -d 'remindDate=1506457105277&brokerageSaId=1' "http://localhost:8080/admin/brokerageSaRemind/add"`<br/>
<br/>
查询(提前扣佣类)待提醒列表:<br/>
`http://localhost:8080/admin/brokerageSaRemind/listByDate?date=1516457105277`<br/>
date:时间参数(列出该时间之前的所有待提醒记录,必填)<br/>
adviserId:顾问编号(可选,默认为当前登录的顾问)<br/>
<br/>
通过BrokerageSaId删除提醒:<br/>
`http://localhost:8080/admin/brokerageSaRemind/deleteRemindByBrokerageSaId?brokerageSaId=1`<br/>
brokerageSaId:BrokerageSaId(必填)<br/>
<br/>
修改提醒状态:<br/>
`curl -X POST -d 'id=1&state=DISABLED' "http://localhost:8080/admin/remind/updateStateById"`<br/>
id:提醒编号(必填)<br/>
state:提醒状态(必填,ENABLED:显示,DISABLED:不显示)<br/>
<br/>
*签证列表时间倒序排列:<br/>
`http://localhost:8080/admin/visaRemind/listVisaRemindDateDesc`<br/>
adviserId:顾问编号(可选,默认为当前登录的顾问)<br/>
pageNum:页码(必填)<br/>
pageSize:每页显示行数(必填)<br/>
<br/>
*24小时未审核订单:<br/>
`GET``http://localhost:8080/admin/dashboard/NotReviewedServiceOrder`<br/>
thisMonth:是否是本月 true/false.不是本月限制20条，是本月没有限制.<br/>
officialId:文案id<br/>
<br>
*case数:<br/>
`GET``http://localhost:8080/admin/dashboard/caseCount`<br/>
days: M代表本月,W代表本周,不传代表全部.<br/>
officialId:(必需)文案id<br/>
state:状态,OREVIEW:审核中的订单状态;COMPLETE:申请成功<br/>
<br/>





