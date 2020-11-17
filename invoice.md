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
invoiceIds(必填 发票编号 SC 表示留学 ，SF表示 签证)<br>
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
"idList":"1,2,3",<br>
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
参数都是必须的,将上面的参数转换成json字符串传值<br>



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
`GET` `http://localhost:8080/admin/invoice/addSchool?company=Compass Education and Migration Pty Ltd&branch=BNE`<br>
company:公司名字 （必填）<br>
branch:地区 （必填）<br>
<br>

保存school invoice<br>
`POST` `http://localhost:8080/admin/invoice/saveSchoolInvoice` <br>
{<br>
       "invoiceDate": "2020-10-12 00:00:00.0",<br>
	"email": "def@qq.com",<br>
	"company": "edf company",<br>
        "companyId":2,<br>
	"abn": "123456",<br>
	"address": "yunnan",<br>
	"tel": "17722667215",<br>
	"invoiceNo": "20201004S",<br>
	"note": "mei",<br>
	"accountname": "def company",<br>
	"billto_id": 1,<br>
	"bsb": "222222",<br>
	"accountno": "333333",<br>
	"state": "NORMAL",<br>
	"branch": "SYD",<br>
	"idList": "1,2,3",<br>
	"normal": [<br>
		{<br>
			"id": 1,<br>
			"studentname": "z",<br>
			"dob": "2020-1-1",<br>
			"studentId": 1,<br>
			"course": "c",<br>
			"startDate": "2020-10-12",<br>
			"instalMent": "z",<br>
			"tuitionFee": 1,<br>
			"bonus": 1,<br>
			"commissionrate": 1,<br>
			"commission": 1,<br>
		},
		{
			"id": 1,<br>
			"studentname": "z",<br>
			"dob": "2020-10-12",<br>
			"studentId": 1,<br>
			"course": "z",<br>
			"startDate": "2020-10-12",<br>
			"instalMent": "z",<br>
			"tuitionFee": 1,<br>
			"bonus": 1,<br>
			"commissionrate": 1,<br>
			"commission": 1<br>
		}<br>
	],<br>
      "marketing": [<br>
		{<br>
			"id": 1,<br>
			"studentname": "z",<br>
			"dob": "2020-1-1",<br>
			"studentId": 1,<br>
			"course": "c",<br>
			"startDate": "2020-10-12",<br>
			"instalMent": "z",<br>
			"tuitionFee": 1,<br>
			"marketing": 4<br>
		}]<br>

}<br>
都是必需的,json字符串传值, 这是两种都传的情况，只填写一个表的时候，另外一个就为null。比如填写normal的时候，marketing的json字符串就为null。<br>
<br>
<br>
保存pdf文件<br>
`GET``http://localhost:8080/admin/invoice/pdfPrint?invoiceNo=20201001S&invoiceIds=SF`<br>
invoiceNo (必选，发票号)<br>
invoiceIds (必选，ids 为 SF:签证 SC:留学)<br>
<br>
更改invoice<br>
`POST``http://localhost:8080/admin/invoice/update`<br>
修改servicefee的:{<br>
	"email": "account@zhinanzhen.org",<br>
	"company": "Compass Education and Migration Pty Ltd",<br>
	"abn": "17 613 203 419",<br>
	"address": "402/630 George St, Sydney NSW 2000, Australia",<br>
	"tel": "+61-2-9670 3779",<br>
	"invoiceNo": "2020111S",<br>
	"note": "hahah 这是测试",<br>
	"accountname": "Compass Education and Migration Pty Ltd",<br>
	"bsb": "062 759",<br>
	"accountno": "1034  6855",<br>
	"branch": "SYD",<br>
        "idList": "1",<br>
	"description": [<br>
		{<br>
			"id": 1,<br>
			"description": "xiugai test",<br>
			"unitPrice": 12,<br>
			"quantity": 1,<br>
			"amount": 12<br>
		},<br>
		{<br>
			"id": 2,<br>
			"description": "haishi tet",<br>
			"unitPrice": 12,<br>
			"quantity": 1,<br>
			"amount": 12<br>
		}   ]   }<br>
修改school的:{<br>
{<br>
	"invoiceDate": "2020-11-17",<br>
	"email": "account@zhinanzhen.org",<br>
	"company": "Compass Education and Migration Pty Ltd",<br>
	"companyId": 1,<br>
	"abn": "17 613 203 419",<br>
	"address": "402/630 George St, Sydney NSW 2000, Australia",<br>
	"tel": "+61-2-9670 3779",<br>
	"invoiceNo": "2020112M",<br>
	"note": "ai ya ai test",<br>
	"accountname": "Compass Education and Migration Pty Ltd",<br>
	"bsb": "062 759",<br>
	"accountno": "1034  6855",<br>
	"billto_id": "1",<br>
	"branch": "SYD",<br>
	"idList": "49",<br>
	"description": [<br>
		{<br>
			"id": 1,<br>
			"studentname": "aiya a test",<br>
			"dob": "2020-09-01 00:00:00",<br>
			"studentId": "100012",<br>
			"course": "Diploma & Elicos",<br>
			"startDate": "2020-09-30 00:00:00",<br>
			"instalMent": "2",<br>
			"tuitionFee": "6000",<br>
			"commissionrate": "5%",<br>
			"commission": "400",<br>
			"bonus": "500"<br>
		},<br>
		{<br>
			"id": 2,<br>
			"studentname": "aiya a test",<br>
			"dob": "2020-11-01 00:00:00",<br>
			"studentId": "100012",<br>
			"course": "Diploma & Elicos",<br>
			"startDate": "2020-09-30 00:00:00",<br>
			"instalMent": "1",<br>
			"tuitionFee": "6000",<br>
			"commissionrate": "5%",<br>
			"commission": "400",<br>
			"bonus": "500",<br>
			"marketing": 100<br>
		}<br>
	]<br>
}<br>

