**# ----create the XML file in the D:\temp；**
BCP "select [LoadCommandID],[PublicID], [AddressLine1], CreateTime from [ClaimCenter].[dbo].[cc_address] for xml raw('cc_address'), elements" QUERYOUT "d:\temp\test.XML" -c -t -T -S localhost


**# ----Add the version info at first；**
BCP "select '<?xml version="1.0"?>'+ char(10) + (select [LoadCommandID],[PublicID], [AddressLine1], CreateTime from [ClaimCenter].[dbo].[cc_address] for xml raw('cc_address'), elements)" QUERYOUT "d:\temp\test.XML" -c -t -T -S localhost


**# ----\t, \n, \s in SQLSever；**
char(9)  水平制表符
char(10) 换行键
char(13) 回车键

**# ----stuff()实现相同ID的列，其字符串水平拼接(合并列)；**
/* stuff(param1, startIndex, length, param2)
说明：将param1中自startIndex(SQL中都是从1开始，而非0)起，删除length个字符，然后用param2替换删掉的字符。*/
SELECT id, value = stuff((SELECT ',' + value FROM tb AS t WHERE t.id = tb.id FOR xml path('')), 1, 1, '') FROM tb
GROUP BY id

**# ----issue：FOR XML does not support CLR types - cast CLR types explicitly into one of the supported types in FOR XML queries.**
这个问题是由于指定for xml的表里有Geography类型的列，解决的方法是：x(类型为Geo的列).ToString 这样Geo的列会变为Point(经纬度值)