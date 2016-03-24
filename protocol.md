### 服务报文协议

> 以Thrift协议为基础，进行自定义服务化的报文。

#### 通讯协议报文
|序号|名称|类型|长度|备注|
|---|---|---|---|---|
|1|length|int32|4|整包长度|Big-Endian编码|
|2|stx|int8|1|起始符|固定值：0x02|
|3|version|string|变长|协议版本号|
|4|protocol|int8|1|

包体协议

可选值：

0：thrift binary

1：thrift compressed binary

2：thrift json

3：xml format
5	seqid	int32	4	调用序列号
6	header	struct	变长	

包头

使用protocol指定的编码进行序列化
7	body	struct	变长	

包体

使用protocol指定的编码进行序列化
8	etx	int8	1	结束符 固定值：0x03
请求包体报文
结构体名称：SoaHeader
序号	名称	类型	是否必填	备注
1	serviceName	string	Y	服务名称
2	methodName	string	Y	方法名称
3	versionName	string	Y	版本号
4	callerFrom	string	Y	

调用源

可选值：

web

wap

app

oss

service

other
5	callerIP	string	Y	调用源IP
15	operatorId	int32	N	操作人编号
16	operatorName	string	N	操作人名称
17	customerId	int32	N	客户编号
18	customerName	string	N	客户名称
返回包体报文
结构体名称：SoaHeader
序号	名称	类型	是否必填	备注
1	serviceName	string	Y	服务名称
2	methodName	string	Y	方法名称
3	versionName	string	Y	版本号
11	respCode	string	Y	

返回码

0000代表成功，其它错误
12	respMessage	string	Y	返回信息