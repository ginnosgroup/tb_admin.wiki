invoice首页，查询invoice列表<br>
`GET` `http://localhost:8080/admin/invoice/selectInvoice?pageNum=1&pageSize=2`<br>
invoice_no(可选  invoice_no)<br>
kind(可选  SC表示 留学  SF表示 签证)<br>
create_start(开始时间，可选)<br>
create_end(结束时间,可选)<br>
branch（地区，可选）<br>
order_no(佣金订单编号，可选)<br>
state(可选 为字符串 "" 和normal时为正常，canceled 为CANCELED)<br>
pageNum（必填,当前页数）<br>
pageSize（必填 ）<br>
<br>

count 数量接口:<br>
`GET``http://localhost:8080/admin/invoice/count` <br>
invoice_no(可选  invoice_no)<br>
kind(可选  SC表示 留学  SF表示 签证)<br>
create_start(开始时间，可选)<br>
create_end(结束时间,可选)<br>
branch（地区，可选）<br>
order_no(佣金订单编号，可选)<br>
state(可选 为字符串 "" 和normal时为正常，canceled 为CANCELED)<br>
<br>

cancel Tax invoice no<br>
`POST` `http://localhost:8080/admin/invoice/updateState?invoiceNo=20201001S&invoiceIds=SF1`<br>
invoiceNo(必填 invoice_no)<br>
invoiceIds(必填 发票编号)<br>
<br>

查看Tax invoice<br>
`GET`  `http://localhost:8080/admin/invoice/selectInvoiecByNo?invoiceNo=20201001S&invoiceIds=SC1`<br>
invoiceNo(必填 invoice_no)<br>
invoiceIds(必填 发票编号)<br>
marketing(可选 值为null或者"" 时为normal，值为marketing时为专属市场)<br>
<br>

选择地区<br>
`GET`  `http://localhost:8080/admin/invoice/selectAddress`<br>
<br>

add ServiceFee Tax invoice 选择company<br>
`GET`  `http://localhost:8080/admin/invoice/selectCompanySF`<br>
<br>

新增ServiceFee Tax invoce 返回数据<br>
`GET` `http://localhost:8080/admin/invoice/addServicefee?company=Compass Education and Migration Pty Ltd&branch=ADE` <br>
company:公司名字 (必填)<br>
branch:地区名字 （必填）<br>
<br>

add servicefee invoice 关联订单<br>
`POST`  `http://localhost:8080/admin/invoice/relationVisaOrder?idList=1000039,1000042&invoiceNo=20201001M` <br>
idList:需要关联的佣金订单id字符串,逗号隔开（必填）<br>
20201001M: 用来关联的invoice_no (必填) <br>
<br>

保存servicefee invoice <br>
`POST` `http://localhost:8080/admin/invoice/saveServiceFeeInvoice`<br>
{ <br>
"invoiceDate": "2020-10-12 14:40:12.0",<br>
"email": "aa@qq.com",<br>
"company": "def@qq.com",<br>
"abn": "edf company",<br>
"address": "123456",<br>
"tel": "yunnan",<br>
"invoiceNo": "20201003S",<br>
"note": "备注",<br>
"accountname": "1",<br>
"bsb": "mei",<br>
"accountno": "1231213",<br>
"state": "CANCELED",<br>
"branch": "SYD",<br>
"descriptionList": [{<br>
 "id": 3,<br>
 "description": "ssh",<br>
 "unitPrice": 12,<br>
 "quantity": 1,<br>
 "amount": 12<br>
 },{<br>
 "id": 2,<br>
 "description": "ssh VISA",<br>
 "unitPrice": 12,<br>
 "quantity": 1,<br>
 "amount": 12 }]<br>
}<br>
参数都是必须的,



add school 选择company <br>
`GET`  `http://localhost:8080/admin/invoice/selectCompanySC`<br>
<br>

查询billto 公司<br>
`GET` `http://localhost:8080/admin/invoice/selectBillTo`

add bill to company<br>
`POST` `http://localhost:8080/admin/invoice/addBillTo?company=abc&abn=123456&address=nanhu`<br>
company: 公司名字 （必填）<br>
abn: abn(必填)<br>
address: 地址<br>
<br>

add School Tax invoice  返回数据<br>
`POST` `http://localhost:8080/admin/invoice/addSchool?company=Compass Education and Migration Pty Ltd&branch=BNE`<br>
company:公司名字 （必填）<br>
branch:地区 （必填）<br>
<br>

add school invoice 关联订单<br>
`POST`  `http://localhost:8080/admin/invoice/relationCommissionOrder?idList=1,2,3&invoiceNo=20201001M` <br>
idList:需要关联的订单id,字符串,逗号隔开（必填）<br>
20201001M: 用来关联的invoice_no (必填) <br>
<br>
<br>









