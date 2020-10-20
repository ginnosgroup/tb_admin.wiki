invoice首页，查询invoice列表<br>
`http://localhost:8080/admin/invoice/selectInvoice?pageNum=1&pageSize=2`<br>
invoice_no(可选  invoice_no)<br>
kind(可选  SC表示 留学  SF表示 签证)<br>
create_start(开始时间，可选)<br>
create_end(结束时间,可选)<br>
branch（地区，可选）<br>
order_no(佣金订单编号，可选)<br>
pageNum（必填,当前页数）<br>
pageSize（必填 ）<br>
<br>

cancel Tax invoice no<br>
`http://localhost:8080/admin/invoice/updateState?invoiceNo=20201001S&invoiceIds=SF1`<br>
invoiceNo(必填 invoice_no)<br>
invoiceIds(必填 发票编号)<br>
<br>

查看Tax invoice<br>
`http://localhost:8080/admin/invoice/selectInvoiecByNo?invoiceNo=20201001S&invoiceIds=SC1`<br>
invoiceNo(必填 invoice_no)<br>
invoiceIds(必填 发票编号)<br>












