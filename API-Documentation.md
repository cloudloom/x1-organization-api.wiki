### Create Organization

Some explanation. 
```
$curl -v  -H "Content-Type: application/json" -X POST -d "{\"code\":\"70712c62-76fc-42fb-9ed7-     
034322c58e5d\",\"name\":\"ABCBank\",\"description\":\"3a2ef8b2-beb3-40a3-aedb-    
905c9c5a2346\",\"website\":\"d691807b-8e6a-461a-ad5e-c08ccf6eb421\",\"image\":\"1c019ec6-a349-41ac-b2f0-a18c81c2b343\",\"addresses\":[],\"currencies\":[],\"timezones\":[],\"contactPersons\":[],\"phones\":[],\"emails\":[],\"organizationUnits\":[]}" http://localhost:20080/organization-api/organization
* Adding handle: conn: 0x204d360
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x204d360) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> POST /organization-api/organization HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 326
>
* upload completely sent off: 326 out of 326 bytes
< HTTP/1.1 201 Created
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 10:18:15 GMT
<
{"uid":"e6c06b07-bf06-45de-8968-52e2007398ca","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[],"timezones":[],
"contactPersons":[],"phones":[],"emails":[],"organizationUnits":[]}* Connection
#0 to host localhost left intact
$
```

### Get all Organizations

Some explanation. 
```
$curl -v -H "Content-Type: application/json" -X GET http://loc
alhost:20080/organization-api/organization/organizations
* Adding handle: conn: 0x216cd38
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x216cd38) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> GET /organization-api/organization/organizations HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
>
< HTTP/1.1 404 Not Found
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:32:22 GMT
<
{"passive":false,"addresses":[],"currencies":[],"timezones":[],"contactPersons":
[],"phones":[],"emails":[],"organizationUnits":[]}* Connection #0 to host localh
ost left intact
$
```


###Add Organization Unit

Summary to be added.
```     
$curl -v  -H "Content-Type: application/json" -X PUT -d  "{\"p
assive\":false,\"name\":\"Yorkshire \",\"description\":\"86f7f4dc-8e7e-44fd-968c
-e0d5ed05ef54\",\"organizationFunctions\":[\"SALES\",\"PURCHASE\"],\"addresses\"
:[{\"passive\":false,\"name\":\"MMP\",\"building\":\"XYZ Complex\",\"street\":\"
KR Road\",\"region\":\"Basavanagudi\",\"city\":\"Bangalore\",\"district\":\"Bang
alore\",\"state\":\"Karnataka\",\"country\":\"India\",\"zip\":\"560004\",\"addre
ssType\":\"BRANCH\",\"defaultAddress\":false},{\"passive\":false,\"name\":\"MMPB
V\",\"building\":\"Vlasveen\",\"street\":\"9301PS\",\"region\":\"Roden\",\"city\
":\"Roden\",\"district\":\"Roden\",\"state\":\"Roden\",\"country\":\"NL\",\"zip\
":\"9301PS\",\"addressType\":\"HEAD_OFFICE\",\"defaultAddress\":false}],\"contac
tPersons\":[{\"passive\":false,\"firstName\":\"Syed\",\"lastName\":\"Sadath\",\"
birthDay\":1430307967194,\"gender\":\"MALE\",\"image\":\"Image\",\"emails\":{\"s
adath@mmp.com\":\"PERSONAL\"},\"phones\":{\"9898988889888\":\"MOBILE\"},\"person
Types\":[],\"defaultContactPerson\":false}],\"phones\":[{\"passive\":false,\"num
ber\":1430307967197,\"extension\":83857629,\"phoneType\":\"HOME\",\"defaultPhone
\":false,\"defaultContactNumber\":false}],\"emails\":[{\"passive\":false,\"email
\":\"64fe23d3-91f8-4f0e-90d8-9a9d4a415fb2\",\"emailType\":\"BUSINESS\",\"default
Email\":false}],\"departments\":[{\"passive\":false,\"name\":\"Loan\",\"descript
ion\":\"Accountdesc\"}],\"businessLines\":[{\"passive\":false,\"name\":\"Busines
s Line1\",\"description\":\"Business line description\"}],\"children\":[]}" http
://localhost:20080/organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d84
7226a/organizationunit
* Adding handle: conn: 0x9be8d0
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x9be8d0) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/organi
zationunit HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 1318
> Expect: 100-continue
>
< HTTP/1.1 100 Continue
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:05:41 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[],"timezones":[],
"contactPersons":[],"phones":[],"emails":[],"organizationUnits":[{"passive":fals
e,"name":"Yorkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54","orga
nizationFunctions":["PURCHASE","SALES"],"addresses":[{"passive":false,"name":"MM
P","building":"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"B
angalore","district":"Bangalore","state":"Karnataka","country":"India","zip":"56
0004","addressType":"BRANCH","defaultAddress":false},{"passive":false,"name":"MM
PBV","building":"Vlasveen","street":"9301PS","region":"Roden","city":"Roden","di
strict":"Roden","state":"Roden","country":"NL","zip":"9301PS","addressType":"HEA
D_OFFICE","defaultAddress":false}],"contactPersons":[{"passive":false,"firstName
":"Syed","lastName":"Sadath","birthDay":1430307967194,"gender":"MALE","image":"I
mage","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MOBILE"}
,"personTypes":[],"defaultContactPerson":false}],"phones":[{"passive":false,"num
ber":1430307967197,"extension":83857629,"phoneType":"HOME","defaultPhone":false,
"defaultContactNumber":false}],"emails":[{"passive":false,"email":"64fe23d3-91f8
-4f0e-90d8-9a9d4a415fb2","emailType":"BUSINESS","defaultEmail":false}],"departme
nts":[{"passive":false,"name":"Loan","description":"Accountdesc"}],"businessLine
s":[{"passive":false,"name":"Business Line1","description":"Business line descri
ption"}],"children":[]}]}* Connection #0 to host localhost left intact
$
```
###Find Organization By ID

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X GET -d "{\"pas
sive\":false,\"code\":\"70712c62-76fc-42fb-9ed7-034322c58e5d\",\"name\":\"ABCBan
k\",\"description\":\"3a2ef8b2-beb3-40a3-aedb-905c9c5a2346\",\"website\":\"d6918
07b-8e6a-461a-ad5e-c08ccf6eb421\",\"image\":\"1c019ec6-a349-41ac-b2f0-a18c81c2b3
43\",\"addresses\":[],\"currencies\":[],\"timezones\":[],\"contactPersons\":[],\
"phones\":[],\"emails\":[],\"organizationUnits\":[]}"  http://localhost:20080/or
ganization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a
* Adding handle: conn: 0x205d500
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x205d500) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> GET /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a HTTP/1
.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 342
>
* upload completely sent off: 342 out of 342 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:27:19 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[],"timezones":[],
"contactPersons":[],"phones":[],"emails":[],"organizationUnits":[{"passive":fals
e,"name":"Yorkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54","orga
nizationFunctions":["PURCHASE","SALES"],"addresses":[{"passive":false,"name":"MM
PBV","building":"Vlasveen","street":"9301PS","region":"Roden","city":"Roden","di
strict":"Roden","state":"Roden","country":"NL","zip":"9301PS","addressType":"HEA
D_OFFICE","defaultAddress":false},{"passive":false,"name":"MMP","building":"XYZ
Complex","street":"KR Road","region":"Basavanagudi","city":"Bangalore","district
":"Bangalore","state":"Karnataka","country":"India","zip":"560004","addressType"
:"BRANCH","defaultAddress":false}],"contactPersons":[{"passive":false,"firstName
":"Syed","lastName":"Sadath","birthDay":1430307967000,"gender":"MALE","image":"I
mage","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MOBILE"}
,"personTypes":[],"defaultContactPerson":false}],"phones":[{"passive":false,"num
ber":1430307967197,"extension":83857629,"phoneType":"HOME","defaultPhone":false,
"defaultContactNumber":false}],"emails":[{"passive":false,"email":"64fe23d3-91f8
-4f0e-90d8-9a9d4a415fb2","emailType":"BUSINESS","defaultEmail":false}],"departme
nts":[{"passive":false,"name":"Loan","description":"Accountdesc"}],"businessLine
s":[{"passive":false,"name":"Business Line1","description":"Business line descri
ption"}],"children":[]}]}* Connection #0 to host localhost left intact
$
```
###Delete Organization

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X DELETE http://
localhost:20080/organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d84722
6a/
* Adding handle: conn: 0x202ce30
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x202ce30) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> DELETE /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/ HT
TP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
>
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 12:38:30 GMT
<
true* Connection #0 to host localhost left intact
$
```

###Add Base Currency

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"name\":\"INR\",\"iso4217Code\":\"iso4217code\",\"subUnit110\":\"s
ubunit110\",\"image\":\"Image\",\"currencyType\":\"BASE\"}" http://localhost:200
80/organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/basecurren
cy
* Adding handle: conn: 0x210d138
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x210d138) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/basecu
rrency HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 122
>
* upload completely sent off: 122 out of 122 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:38:51 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[{"passive":false,
"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"Imag
e","currencyType":"BASE"}],"timezones":[],"contactPersons":[],"phones":[],"email
s":[],"organizationUnits":[{"passive":false,"name":"Yorkshire ","description":"8
6f7f4dc-8e7e-44fd-968c-e0d5ed05ef54","organizationFunctions":["PURCHASE","SALES"
],"addresses":[{"passive":false,"name":"MMP","building":"XYZ Complex","street":"
KR Road","region":"Basavanagudi","city":"Bangalore","district":"Bangalore","stat
e":"Karnataka","country":"India","zip":"560004","addressType":"BRANCH","defaultA
ddress":false},{"passive":false,"name":"MMPBV","building":"Vlasveen","street":"9
301PS","region":"Roden","city":"Roden","district":"Roden","state":"Roden","count
ry":"NL","zip":"9301PS","addressType":"HEAD_OFFICE","defaultAddress":false}],"co
ntactPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay
":1430307967000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERS
ONAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerso
n":false}],"phones":[{"passive":false,"number":1430307967197,"extension":8385762
9,"phoneType":"HOME","defaultPhone":false,"defaultContactNumber":false}],"emails
":[{"passive":false,"email":"64fe23d3-91f8-4f0e-90d8-9a9d4a415fb2","emailType":"
BUSINESS","defaultEmail":false}],"departments":[{"passive":false,"name":"Loan","
description":"Accountdesc"}],"businessLines":[{"passive":false,"name":"Business
Line1","description":"Business line description"}],"children":[]}]}* Connection
#0 to host localhost left intact
$
```

###Add Time Zone

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"name\":\"GMT\",\"abbreviation\":\"Greenwich\",\"utcOffset\":0,\"i
mage\":\"image\",\"timezoneType\":\"DEFAULT\"}" http://localhost:20080/organizat
ion-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/timezone
* Adding handle: conn: 0x209d0e8
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x209d0e8) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/timezo
ne HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 112
>
* upload completely sent off: 112 out of 112 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:42:27 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[{"passive":false,
"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"Imag
e","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","abbreviat
ion":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}],"conta
ctPersons":[],"phones":[],"emails":[],"organizationUnits":[{"passive":false,"nam
e":"Yorkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54","organizati
onFunctions":["PURCHASE","SALES"],"addresses":[{"passive":false,"name":"MMP","bu
ilding":"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"Bangalo
re","district":"Bangalore","state":"Karnataka","country":"India","zip":"560004",
"addressType":"BRANCH","defaultAddress":false},{"passive":false,"name":"MMPBV","
building":"Vlasveen","street":"9301PS","region":"Roden","city":"Roden","district
":"Roden","state":"Roden","country":"NL","zip":"9301PS","addressType":"HEAD_OFFI
CE","defaultAddress":false}],"contactPersons":[{"passive":false,"firstName":"Sye
d","lastName":"Sadath","birthDay":1430307967000,"gender":"MALE","image":"Image",
"emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MOBILE"},"pers
onTypes":[],"defaultContactPerson":false}],"phones":[{"passive":false,"number":1
430307967197,"extension":83857629,"phoneType":"HOME","defaultPhone":false,"defau
ltContactNumber":false}],"emails":[{"passive":false,"email":"64fe23d3-91f8-4f0e-
90d8-9a9d4a415fb2","emailType":"BUSINESS","defaultEmail":false}],"departments":[
{"passive":false,"name":"Loan","description":"Accountdesc"}],"businessLines":[{"
passive":false,"name":"Business Line1","description":"Business line description"
}],"children":[]}]}* Connection #0 to host localhost left intact
$
```

###Add Organization Unit Below

Summary to be added.
```    
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"name\":\"Yorkshire\",\"description\":\"c10ada66-224b-44c9-95a4-dd
d69b40c9e9\",\"organizationFunctions\":[\"SALES\",\"PURCHASE\"],\"addresses\":[{
\"passive\":false,\"name\":\"MMP\",\"building\":\"XYZ Complex\",\"street\":\"KR
Road\",\"region\":\"Basavanagudi\",\"city\":\"Bangalore\",\"district\":\"Bangalo
re\",\"state\":\"Karnataka\",\"country\":\"India\",\"zip\":\"560004\",\"addressT
ype\":\"BRANCH\",\"defaultAddress\":false},{\"passive\":false,\"name\":\"MMPBV\"
,\"building\":\"Vlasveen\",\"street\":\"9301PS\",\"region\":\"Roden\",\"city\":\
"Roden\",\"district\":\"Roden\",\"state\":\"Roden\",\"country\":\"NL\",\"zip\":\
"9301PS\",\"addressType\":\"HEAD_OFFICE\",\"defaultAddress\":false}],\"contactPe
rsons\":[{\"passive\":false,\"firstName\":\"Syed\",\"lastName\":\"Sadath\",\"bir
thDay\":1430308269830,\"gender\":\"MALE\",\"image\":\"Image\",\"emails\":{\"sada
th@mmp.com\":\"PERSONAL\"},\"phones\":{\"9898988889888\":\"MOBILE\"},\"personTyp
es\":[],\"defaultContactPerson\":false}],\"phones\":[{\"passive\":false,\"number
\":1430308269831,\"extension\":84160263,\"phoneType\":\"HOME\",\"defaultPhone\":
false,\"defaultContactNumber\":false}],\"emails\":[{\"passive\":false,\"email\":
\"a26204c9-2cf6-44ca-8393-0650484d6800\",\"emailType\":\"BUSINESS\",\"defaultEma
il\":false}],\"departments\":[{\"passive\":false,\"name\":\"Loan\",\"description
\":\"Accountdesc\"}],\"businessLines\":[{\"passive\":false,\"name\":\"Business L
ine1\",\"description\":\"Business line description\"}],\"children\":[]}" http://
localhost:20080/organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d84722
6a/organizationunit/5e413381-3228-4e84-9714-d542cf350492/below
* Adding handle: conn: 0x8cea38
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x8cea38) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/organi
zationunit/5e413381-3228-4e84-9714-d542cf350492/below HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 1317
> Expect: 100-continue
>
< HTTP/1.1 100 Continue
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:47:05 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[{"passive":false,
"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"Imag
e","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","abbreviat
ion":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}],"conta
ctPersons":[],"phones":[],"emails":[],"organizationUnits":[{"passive":false,"nam
e":"Yorkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54","organizati
onFunctions":["PURCHASE","SALES"],"addresses":[{"passive":false,"name":"MMPBV","
building":"Vlasveen","street":"9301PS","region":"Roden","city":"Roden","district
":"Roden","state":"Roden","country":"NL","zip":"9301PS","addressType":"HEAD_OFFI
CE","defaultAddress":false},{"passive":false,"name":"MMP","building":"XYZ Comple
x","street":"KR Road","region":"Basavanagudi","city":"Bangalore","district":"Ban
galore","state":"Karnataka","country":"India","zip":"560004","addressType":"BRAN
CH","defaultAddress":false}],"contactPersons":[{"passive":false,"firstName":"Sye
d","lastName":"Sadath","birthDay":1430307967000,"gender":"MALE","image":"Image",
"emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MOBILE"},"pers
onTypes":[],"defaultContactPerson":false}],"phones":[{"passive":false,"number":1
430307967197,"extension":83857629,"phoneType":"HOME","defaultPhone":false,"defau
ltContactNumber":false}],"emails":[{"passive":false,"email":"64fe23d3-91f8-4f0e-
90d8-9a9d4a415fb2","emailType":"BUSINESS","defaultEmail":false}],"departments":[
{"passive":false,"name":"Loan","description":"Accountdesc"}],"businessLines":[{"
passive":false,"name":"Business Line1","description":"Business line description"
}],"children":[{"passive":false,"name":"Yorkshire","description":"c10ada66-224b-
44c9-95a4-ddd69b40c9e9","organizationFunctions":["PURCHASE","SALES"],"addresses"
:[{"passive":false,"name":"MMPBV","building":"Vlasveen","street":"9301PS","regio
n":"Roden","city":"Roden","district":"Roden","state":"Roden","country":"NL","zip
":"9301PS","addressType":"HEAD_OFFICE","defaultAddress":false},{"passive":false,
"name":"MMP","building":"XYZ Complex","street":"KR Road","region":"Basavanagudi"
,"city":"Bangalore","district":"Bangalore","state":"Karnataka","country":"India"
,"zip":"560004","addressType":"BRANCH","defaultAddress":false}],"contactPersons"
:[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":14303082698
30,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"phone
s":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":false}],"p
hones":[{"passive":false,"number":1430308269831,"extension":84160263,"phoneType"
:"HOME","defaultPhone":false,"defaultContactNumber":false}],"emails":[{"passive"
:false,"email":"a26204c9-2cf6-44ca-8393-0650484d6800","emailType":"BUSINESS","de
faultEmail":false}],"departments":[{"passive":false,"name":"Loan","description":
"Accountdesc"}],"businessLines":[{"passive":false,"name":"Business Line1","descr
iption":"Business line description"}],"children":[]}]}]}* Connection #0 to host
localhost left intact
$
```

###Add Contact Person

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"firstName\":\"Syed\",\"lastName\":\"Sadath\",\"birthDay\":1430222
508322,\"gender\":\"MALE\",\"image\":\"Image\",\"emails\":{\"sadath@mmp.com\":\"
PERSONAL\"},\"phones\":{\"9898988889888\":\"MOBILE\"},\"personTypes\":[],\"defau
ltContactPerson\":false}" http://localhost:20080/organization-api/organization/1
3c7abaf-bb24-4ab2-bfe9-a112d847226a/contactperson
* Adding handle: conn: 0x1f8d360
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x1f8d360) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/contac
tperson HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 234
>
* upload completely sent off: 234 out of 234 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:51:26 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[{"passive":false,
"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"Imag
e","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","abbreviat
ion":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}],"conta
ctPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1
430222508322,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONA
L"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":
false}],"phones":[],"emails":[],"organizationUnits":[{"passive":false,"name":"Yo
rkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54","organizationFunc
tions":["PURCHASE","SALES"],"addresses":[{"passive":false,"name":"MMP","building
":"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"Bangalore","d
istrict":"Bangalore","state":"Karnataka","country":"India","zip":"560004","addre
ssType":"BRANCH","defaultAddress":false},{"passive":false,"name":"MMPBV","buildi
ng":"Vlasveen","street":"9301PS","region":"Roden","city":"Roden","district":"Rod
en","state":"Roden","country":"NL","zip":"9301PS","addressType":"HEAD_OFFICE","d
efaultAddress":false}],"contactPersons":[{"passive":false,"firstName":"Syed","la
stName":"Sadath","birthDay":1430307967000,"gender":"MALE","image":"Image","email
s":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MOBILE"},"personType
s":[],"defaultContactPerson":false}],"phones":[{"passive":false,"number":1430307
967197,"extension":83857629,"phoneType":"HOME","defaultPhone":false,"defaultCont
actNumber":false}],"emails":[{"passive":false,"email":"64fe23d3-91f8-4f0e-90d8-9
a9d4a415fb2","emailType":"BUSINESS","defaultEmail":false}],"departments":[{"pass
ive":false,"name":"Loan","description":"Accountdesc"}],"businessLines":[{"passiv
e":false,"name":"Business Line1","description":"Business line description"}],"ch
ildren":[{"passive":false,"name":"Yorkshire","description":"c10ada66-224b-44c9-9
5a4-ddd69b40c9e9","organizationFunctions":["PURCHASE","SALES"],"addresses":[{"pa
ssive":false,"name":"MMP","building":"XYZ Complex","street":"KR Road","region":"
Basavanagudi","city":"Bangalore","district":"Bangalore","state":"Karnataka","cou
ntry":"India","zip":"560004","addressType":"BRANCH","defaultAddress":false},{"pa
ssive":false,"name":"MMPBV","building":"Vlasveen","street":"9301PS","region":"Ro
den","city":"Roden","district":"Roden","state":"Roden","country":"NL","zip":"930
1PS","addressType":"HEAD_OFFICE","defaultAddress":false}],"contactPersons":[{"pa
ssive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1430308269000,"ge
nder":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9
898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":false}],"phones"
:[{"passive":false,"number":1430308269831,"extension":84160263,"phoneType":"HOME
","defaultPhone":false,"defaultContactNumber":false}],"emails":[{"passive":false
,"email":"a26204c9-2cf6-44ca-8393-0650484d6800","emailType":"BUSINESS","defaultE
mail":false}],"departments":[{"passive":false,"name":"Loan","description":"Accou
ntdesc"}],"businessLines":[{"passive":false,"name":"Business Line1","description
":"Business line description"}],"children":[]}]}]}* Connection #0 to host localhost left intact
$
```
###Set Default Contact Person

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"firstName\":\"Syed\",\"lastName\":\"Sadath\",\"birthDay\":1430222
582321,\"gender\":\"MALE\",\"image\":\"Image\",\"emails\":{\"sadath@mmp.com\":\"
PERSONAL\"},\"phones\":{\"9898988889888\":\"MOBILE\"},\"personTypes\":[],\"defau
ltContactPerson\":false}" http://localhost:20080/organization-api/organization/1
3c7abaf-bb24-4ab2-bfe9-a112d847226a/contactperson/default
* Adding handle: conn: 0x21bd3b8
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x21bd3b8) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/contac
tperson/default HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 234
>
* upload completely sent off: 234 out of 234 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:54:32 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[{"passive":false,
"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"Imag
e","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","abbreviat
ion":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}],"conta
ctPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1
430222508000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONA
L"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":
false},{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":143022
2582321,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"
phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":true}
],"phones":[],"emails":[],"organizationUnits":[{"passive":false,"name":"Yorkshir
e ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54","organizationFunctions"
:["PURCHASE","SALES"],"addresses":[{"passive":false,"name":"MMPBV","building":"V
lasveen","street":"9301PS","region":"Roden","city":"Roden","district":"Roden","s
tate":"Roden","country":"NL","zip":"9301PS","addressType":"HEAD_OFFICE","default
Address":false},{"passive":false,"name":"MMP","building":"XYZ Complex","street":
"KR Road","region":"Basavanagudi","city":"Bangalore","district":"Bangalore","sta
te":"Karnataka","country":"India","zip":"560004","addressType":"BRANCH","default
Address":false}],"contactPersons":[{"passive":false,"firstName":"Syed","lastName
":"Sadath","birthDay":1430307967000,"gender":"MALE","image":"Image","emails":{"s
adath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],
"defaultContactPerson":false}],"phones":[{"passive":false,"number":1430307967197
,"extension":83857629,"phoneType":"HOME","defaultPhone":false,"defaultContactNum
ber":false}],"emails":[{"passive":false,"email":"64fe23d3-91f8-4f0e-90d8-9a9d4a4
15fb2","emailType":"BUSINESS","defaultEmail":false}],"departments":[{"passive":f
alse,"name":"Loan","description":"Accountdesc"}],"businessLines":[{"passive":fal
se,"name":"Business Line1","description":"Business line description"}],"children
":[{"passive":false,"name":"Yorkshire","description":"c10ada66-224b-44c9-95a4-dd
d69b40c9e9","organizationFunctions":["PURCHASE","SALES"],"addresses":[{"passive"
:false,"name":"MMPBV","building":"Vlasveen","street":"9301PS","region":"Roden","
city":"Roden","district":"Roden","state":"Roden","country":"NL","zip":"9301PS","
addressType":"HEAD_OFFICE","defaultAddress":false},{"passive":false,"name":"MMP"
,"building":"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"Ban
galore","district":"Bangalore","state":"Karnataka","country":"India","zip":"5600
04","addressType":"BRANCH","defaultAddress":false}],"contactPersons":[{"passive"
:false,"firstName":"Syed","lastName":"Sadath","birthDay":1430308269000,"gender":
"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988
889888":"MOBILE"},"personTypes":[],"defaultContactPerson":false}],"phones":[{"pa
ssive":false,"number":1430308269831,"extension":84160263,"phoneType":"HOME","def
aultPhone":false,"defaultContactNumber":false}],"emails":[{"passive":false,"emai
l":"a26204c9-2cf6-44ca-8393-0650484d6800","emailType":"BUSINESS","defaultEmail":
false}],"departments":[{"passive":false,"name":"Loan","description":"Accountdesc
"}],"businessLines":[{"passive":false,"name":"Business Line1","description":"Bus
iness line description"}],"children":[]}]}]}* Connection #0 to host localhost left intact
$
```

###Add Contact Number

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"number\":1430222633695,\"extension\":-1475873,\"phoneType\":\"HOM
E\",\"defaultPhone\":false,\"defaultContactNumber\":false}" http://localhost:200
80/organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/contactnum
ber
* Adding handle: conn: 0x21ad128
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x21ad128) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/contac
tnumber HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 130
>
* upload completely sent off: 130 out of 130 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:57:30 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[{"passive":false,
"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"Imag
e","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","abbreviat
ion":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}],"conta
ctPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1
430222582000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONA
L"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":
true},{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1430222
508000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"p
hones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":false}
],"phones":[{"passive":false,"number":1430222633695,"extension":-1475873,"phoneT
ype":"HOME","defaultPhone":false,"defaultContactNumber":false}],"emails":[],"org
anizationUnits":[{"passive":false,"name":"Yorkshire ","description":"86f7f4dc-8e
7e-44fd-968c-e0d5ed05ef54","organizationFunctions":["PURCHASE","SALES"],"address
es":[{"passive":false,"name":"MMPBV","building":"Vlasveen","street":"9301PS","re
gion":"Roden","city":"Roden","district":"Roden","state":"Roden","country":"NL","
zip":"9301PS","addressType":"HEAD_OFFICE","defaultAddress":false},{"passive":fal
se,"name":"MMP","building":"XYZ Complex","street":"KR Road","region":"Basavanagu
di","city":"Bangalore","district":"Bangalore","state":"Karnataka","country":"Ind
ia","zip":"560004","addressType":"BRANCH","defaultAddress":false}],"contactPerso
ns":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":14303079
67000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"ph
ones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":false}]
,"phones":[{"passive":false,"number":1430307967197,"extension":83857629,"phoneTy
pe":"HOME","defaultPhone":false,"defaultContactNumber":false}],"emails":[{"passi
ve":false,"email":"64fe23d3-91f8-4f0e-90d8-9a9d4a415fb2","emailType":"BUSINESS",
"defaultEmail":false}],"departments":[{"passive":false,"name":"Loan","descriptio
n":"Accountdesc"}],"businessLines":[{"passive":false,"name":"Business Line1","de
scription":"Business line description"}],"children":[{"passive":false,"name":"Yo
rkshire","description":"c10ada66-224b-44c9-95a4-ddd69b40c9e9","organizationFunct
ions":["PURCHASE","SALES"],"addresses":[{"passive":false,"name":"MMP","building"
:"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"Bangalore","di
strict":"Bangalore","state":"Karnataka","country":"India","zip":"560004","addres
sType":"BRANCH","defaultAddress":false},{"passive":false,"name":"MMPBV","buildin
g":"Vlasveen","street":"9301PS","region":"Roden","city":"Roden","district":"Rode
n","state":"Roden","country":"NL","zip":"9301PS","addressType":"HEAD_OFFICE","de
faultAddress":false}],"contactPersons":[{"passive":false,"firstName":"Syed","las
tName":"Sadath","birthDay":1430308269000,"gender":"MALE","image":"Image","emails
":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MOBILE"},"personTypes
":[],"defaultContactPerson":false}],"phones":[{"passive":false,"number":14303082
69831,"extension":84160263,"phoneType":"HOME","defaultPhone":false,"defaultConta
ctNumber":false}],"emails":[{"passive":false,"email":"a26204c9-2cf6-44ca-8393-06
50484d6800","emailType":"BUSINESS","defaultEmail":false}],"departments":[{"passi
ve":false,"name":"Loan","description":"Accountdesc"}],"businessLines":[{"passive
":false,"name":"Business Line1","description":"Business line description"}],"chi
ldren":[]}]}]}* Connection #0 to host localhost left intact
$
```
###Set Default Contact Number

Summary to be added.

```
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"number\":1430222805220,\"extension\":-1304348,\"phoneType\":\"HOM
E\",\"defaultPhone\":false,\"defaultContactNumber\":false}" http://localhost:200
80/organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/contactnum
ber/default
* Adding handle: conn: 0x8bd188
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x8bd188) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/contac
tnumber/default HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 130
>
* upload completely sent off: 130 out of 130 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 11:59:43 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[{"passive":false,
"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"Imag
e","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","abbreviat
ion":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}],"conta
ctPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1
430222508000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONA
L"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":
false},{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":143022
2582000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"
phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":true}
],"phones":[{"passive":false,"number":1430222805220,"extension":-1304348,"phoneT
ype":"HOME","defaultPhone":true,"defaultContactNumber":true},{"passive":false,"n
umber":1430222633695,"extension":-1475873,"phoneType":"HOME","defaultPhone":fals
e,"defaultContactNumber":false}],"emails":[],"organizationUnits":[{"passive":fal
se,"name":"Yorkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54","org
anizationFunctions":["PURCHASE","SALES"],"addresses":[{"passive":false,"name":"M
MP","building":"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"
Bangalore","district":"Bangalore","state":"Karnataka","country":"India","zip":"5
60004","addressType":"BRANCH","defaultAddress":false},{"passive":false,"name":"M
MPBV","building":"Vlasveen","street":"9301PS","region":"Roden","city":"Roden","d
istrict":"Roden","state":"Roden","country":"NL","zip":"9301PS","addressType":"HE
AD_OFFICE","defaultAddress":false}],"contactPersons":[{"passive":false,"firstNam
e":"Syed","lastName":"Sadath","birthDay":1430307967000,"gender":"MALE","image":"
Image","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MOBILE"
},"personTypes":[],"defaultContactPerson":false}],"phones":[{"passive":false,"nu
mber":1430307967197,"extension":83857629,"phoneType":"HOME","defaultPhone":false
,"defaultContactNumber":false}],"emails":[{"passive":false,"email":"64fe23d3-91f
8-4f0e-90d8-9a9d4a415fb2","emailType":"BUSINESS","defaultEmail":false}],"departm
ents":[{"passive":false,"name":"Loan","description":"Accountdesc"}],"businessLin
es":[{"passive":false,"name":"Business Line1","description":"Business line descr
iption"}],"children":[{"passive":false,"name":"Yorkshire","description":"c10ada6
6-224b-44c9-95a4-ddd69b40c9e9","organizationFunctions":["PURCHASE","SALES"],"add
resses":[{"passive":false,"name":"MMPBV","building":"Vlasveen","street":"9301PS"
,"region":"Roden","city":"Roden","district":"Roden","state":"Roden","country":"N
L","zip":"9301PS","addressType":"HEAD_OFFICE","defaultAddress":false},{"passive"
:false,"name":"MMP","building":"XYZ Complex","street":"KR Road","region":"Basava
nagudi","city":"Bangalore","district":"Bangalore","state":"Karnataka","country":
"India","zip":"560004","addressType":"BRANCH","defaultAddress":false}],"contactP
ersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1430
308269000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"}
,"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":fal
se}],"phones":[{"passive":false,"number":1430308269831,"extension":84160263,"pho
neType":"HOME","defaultPhone":false,"defaultContactNumber":false}],"emails":[{"p
assive":false,"email":"a26204c9-2cf6-44ca-8393-0650484d6800","emailType":"BUSINE
SS","defaultEmail":false}],"departments":[{"passive":false,"name":"Loan","descri
ption":"Accountdesc"}],"businessLines":[{"passive":false,"name":"Business Line1"
,"description":"Business line description"}],"children":[]}]}]}* Connection #0 to host localhost left intact
$
```

###Add Email

Summary to be added.

 ```  
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"email\":\"xyz@gmail.com\",\"emailType\":\"BUSINESS\",\"defaultEma
il\":false}" http://localhost:20080/organization-api/organization/13c7abaf-bb24-
4ab2-bfe9-a112d847226a/email
* Adding handle: conn: 0x201cff8
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x201cff8) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/email
HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 85
>
* upload completely sent off: 85 out of 85 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 12:02:12 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[{"passive":false,
"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"Imag
e","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","abbreviat
ion":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}],"conta
ctPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1
430222582000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONA
L"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":
true},{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1430222
508000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"p
hones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":false}
],"phones":[{"passive":false,"number":1430222805220,"extension":-1304348,"phoneT
ype":"HOME","defaultPhone":true,"defaultContactNumber":true},{"passive":false,"n
umber":1430222633695,"extension":-1475873,"phoneType":"HOME","defaultPhone":fals
e,"defaultContactNumber":false}],"emails":[{"passive":false,"email":"xyz@gmail.c
om","emailType":"BUSINESS","defaultEmail":false}],"organizationUnits":[{"passive
":false,"name":"Yorkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54"
,"organizationFunctions":["PURCHASE","SALES"],"addresses":[{"passive":false,"nam
e":"MMP","building":"XYZ Complex","street":"KR Road","region":"Basavanagudi","ci
ty":"Bangalore","district":"Bangalore","state":"Karnataka","country":"India","zi
p":"560004","addressType":"BRANCH","defaultAddress":false},{"passive":false,"nam
e":"MMPBV","building":"Vlasveen","street":"9301PS","region":"Roden","city":"Rode
n","district":"Roden","state":"Roden","country":"NL","zip":"9301PS","addressType
":"HEAD_OFFICE","defaultAddress":false}],"contactPersons":[{"passive":false,"fir
stName":"Syed","lastName":"Sadath","birthDay":1430307967000,"gender":"MALE","ima
ge":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MO
BILE"},"personTypes":[],"defaultContactPerson":false}],"phones":[{"passive":fals
e,"number":1430307967197,"extension":83857629,"phoneType":"HOME","defaultPhone":
false,"defaultContactNumber":false}],"emails":[{"passive":false,"email":"64fe23d
3-91f8-4f0e-90d8-9a9d4a415fb2","emailType":"BUSINESS","defaultEmail":false}],"de
partments":[{"passive":false,"name":"Loan","description":"Accountdesc"}],"busine
ssLines":[{"passive":false,"name":"Business Line1","description":"Business line
description"}],"children":[{"passive":false,"name":"Yorkshire","description":"c1
0ada66-224b-44c9-95a4-ddd69b40c9e9","organizationFunctions":["PURCHASE","SALES"]
,"addresses":[{"passive":false,"name":"MMPBV","building":"Vlasveen","street":"93
01PS","region":"Roden","city":"Roden","district":"Roden","state":"Roden","countr
y":"NL","zip":"9301PS","addressType":"HEAD_OFFICE","defaultAddress":false},{"pas
sive":false,"name":"MMP","building":"XYZ Complex","street":"KR Road","region":"B
asavanagudi","city":"Bangalore","district":"Bangalore","state":"Karnataka","coun
try":"India","zip":"560004","addressType":"BRANCH","defaultAddress":false}],"con
tactPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay"
:1430308269000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSO
NAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson
":false}],"phones":[{"passive":false,"number":1430308269831,"extension":84160263
,"phoneType":"HOME","defaultPhone":false,"defaultContactNumber":false}],"emails"
:[{"passive":false,"email":"a26204c9-2cf6-44ca-8393-0650484d6800","emailType":"B
USINESS","defaultEmail":false}],"departments":[{"passive":false,"name":"Loan","d
escription":"Accountdesc"}],"businessLines":[{"passive":false,"name":"Business L
ine1","description":"Business line description"}],"children":[]}]}]}* Connection
 #0 to host localhost left intact
$
```

###Set Default Email

Summary to be added.

```
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"email\":\"xyz@gmail.com\",\"emailType\":\"BUSINESS\",\"defaultEma
il\":false}" http://localhost:20080/organization-api/organization/13c7abaf-bb24-
4ab2-bfe9-a112d847226a/email/default
* Adding handle: conn: 0x205d030
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x205d030) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/email/
default HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 85
>
* upload completely sent off: 85 out of 85 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 12:07:27 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[],"currencies":[{"passive":false,
"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"Imag
e","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","abbreviat
ion":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}],"conta
ctPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1
430222508000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONA
L"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":
false},{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":143022
2582000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"
phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":true}
],"phones":[{"passive":false,"number":1430222633695,"extension":-1475873,"phoneT
ype":"HOME","defaultPhone":false,"defaultContactNumber":false},{"passive":false,
"number":1430222805220,"extension":-1304348,"phoneType":"HOME","defaultPhone":tr
ue,"defaultContactNumber":true}],"emails":[{"passive":false,"email":"xyz@gmail.c
om","emailType":"BUSINESS","defaultEmail":false}],"organizationUnits":[{"passive
":false,"name":"Yorkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54"
,"organizationFunctions":["PURCHASE","SALES"],"addresses":[{"passive":false,"nam
e":"MMPBV","building":"Vlasveen","street":"9301PS","region":"Roden","city":"Rode
n","district":"Roden","state":"Roden","country":"NL","zip":"9301PS","addressType
":"HEAD_OFFICE","defaultAddress":false},{"passive":false,"name":"MMP","building"
:"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"Bangalore","di
strict":"Bangalore","state":"Karnataka","country":"India","zip":"560004","addres
sType":"BRANCH","defaultAddress":false}],"contactPersons":[{"passive":false,"fir
stName":"Syed","lastName":"Sadath","birthDay":1430307967000,"gender":"MALE","ima
ge":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MO
BILE"},"personTypes":[],"defaultContactPerson":false}],"phones":[{"passive":fals
e,"number":1430307967197,"extension":83857629,"phoneType":"HOME","defaultPhone":
false,"defaultContactNumber":false}],"emails":[{"passive":false,"email":"64fe23d
3-91f8-4f0e-90d8-9a9d4a415fb2","emailType":"BUSINESS","defaultEmail":false}],"de
partments":[{"passive":false,"name":"Loan","description":"Accountdesc"}],"busine
ssLines":[{"passive":false,"name":"Business Line1","description":"Business line
description"}],"children":[{"passive":false,"name":"Yorkshire","description":"c1
0ada66-224b-44c9-95a4-ddd69b40c9e9","organizationFunctions":["PURCHASE","SALES"]
,"addresses":[{"passive":false,"name":"MMP","building":"XYZ Complex","street":"K
R Road","region":"Basavanagudi","city":"Bangalore","district":"Bangalore","state
":"Karnataka","country":"India","zip":"560004","addressType":"BRANCH","defaultAd
dress":false},{"passive":false,"name":"MMPBV","building":"Vlasveen","street":"93
01PS","region":"Roden","city":"Roden","district":"Roden","state":"Roden","countr
y":"NL","zip":"9301PS","addressType":"HEAD_OFFICE","defaultAddress":false}],"con
tactPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay"
:1430308269000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSO
NAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson
":false}],"phones":[{"passive":false,"number":1430308269831,"extension":84160263
,"phoneType":"HOME","defaultPhone":false,"defaultContactNumber":false}],"emails"
:[{"passive":false,"email":"a26204c9-2cf6-44ca-8393-0650484d6800","emailType":"B
USINESS","defaultEmail":false}],"departments":[{"passive":false,"name":"Loan","d
escription":"Accountdesc"}],"businessLines":[{"passive":false,"name":"Business L
ine1","description":"Business line description"}],"children":[]}]}]}* Connection
 #0 to host localhost left intact
$
```

###Set Head Office

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"name\":\"MMP\",\"building\":\"XYZ Complex\",\"street\":\"KR Road\
",\"region\":\"Basavanagudi\",\"city\":\"Bangalore\",\"district\":\"Bangalore\",
\"state\":\"Karnataka\",\"country\":\"India\",\"zip\":\"560004\",\"addressType\"
:\"BRANCH\",\"defaultAddress\":false}" http://localhost:20080/organization-api/o
rganization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/headoffice
* Adding handle: conn: 0x206d360
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x206d360) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/headof
fice HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 239
>
* upload completely sent off: 239 out of 239 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 12:09:54 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[{"passive":false,"name":"MMP","bu
ilding":"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"Bangalo
re","district":"Bangalore","state":"Karnataka","country":"India","zip":"560004",
"addressType":"HEAD_OFFICE","defaultAddress":true}],"currencies":[{"passive":fal
se,"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","image":"I
mage","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","abbrev
iation":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}],"co
ntactPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay
":1430222582000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERS
ONAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerso
n":true},{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay":1430
222508000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"}
,"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson":fal
se}],"phones":[{"passive":false,"number":1430222805220,"extension":-1304348,"pho
neType":"HOME","defaultPhone":true,"defaultContactNumber":true},{"passive":false
,"number":1430222633695,"extension":-1475873,"phoneType":"HOME","defaultPhone":f
alse,"defaultContactNumber":false}],"emails":[{"passive":false,"email":"xyz@gmai
l.com","emailType":"BUSINESS","defaultEmail":false}],"organizationUnits":[{"pass
ive":false,"name":"Yorkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef
54","organizationFunctions":["PURCHASE","SALES"],"addresses":[{"passive":false,"
name":"MMPBV","building":"Vlasveen","street":"9301PS","region":"Roden","city":"R
oden","district":"Roden","state":"Roden","country":"NL","zip":"9301PS","addressT
ype":"HEAD_OFFICE","defaultAddress":false},{"passive":false,"name":"MMP","buildi
ng":"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"Bangalore",
"district":"Bangalore","state":"Karnataka","country":"India","zip":"560004","add
ressType":"BRANCH","defaultAddress":false}],"contactPersons":[{"passive":false,"
firstName":"Syed","lastName":"Sadath","birthDay":1430307967000,"gender":"MALE","
image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889888":
"MOBILE"},"personTypes":[],"defaultContactPerson":false}],"phones":[{"passive":f
alse,"number":1430307967197,"extension":83857629,"phoneType":"HOME","defaultPhon
e":false,"defaultContactNumber":false}],"emails":[{"passive":false,"email":"64fe
23d3-91f8-4f0e-90d8-9a9d4a415fb2","emailType":"BUSINESS","defaultEmail":false}],
"departments":[{"passive":false,"name":"Loan","description":"Accountdesc"}],"bus
inessLines":[{"passive":false,"name":"Business Line1","description":"Business li
ne description"}],"children":[{"passive":false,"name":"Yorkshire","description":
"c10ada66-224b-44c9-95a4-ddd69b40c9e9","organizationFunctions":["PURCHASE","SALE
S"],"addresses":[{"passive":false,"name":"MMP","building":"XYZ Complex","street"
:"KR Road","region":"Basavanagudi","city":"Bangalore","district":"Bangalore","st
ate":"Karnataka","country":"India","zip":"560004","addressType":"BRANCH","defaul
tAddress":false},{"passive":false,"name":"MMPBV","building":"Vlasveen","street":
"9301PS","region":"Roden","city":"Roden","district":"Roden","state":"Roden","cou
ntry":"NL","zip":"9301PS","addressType":"HEAD_OFFICE","defaultAddress":false}],"
contactPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","birthD
ay":1430308269000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PE
RSONAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPer
son":false}],"phones":[{"passive":false,"number":1430308269831,"extension":84160
263,"phoneType":"HOME","defaultPhone":false,"defaultContactNumber":false}],"emai
ls":[{"passive":false,"email":"a26204c9-2cf6-44ca-8393-0650484d6800","emailType"
:"BUSINESS","defaultEmail":false}],"departments":[{"passive":false,"name":"Loan"
,"description":"Accountdesc"}],"businessLines":[{"passive":false,"name":"Busines
s Line1","description":"Business line description"}],"children":[]}]}]}* Connect
ion #0 to host localhost left intact
$
```

###Move Head Office To

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X PUT -d "{\"pas
sive\":false,\"name\":\"MMP\",\"building\":\"XYZ Complex\",\"street\":\"KR Road\
",\"region\":\"Basavanagudi\",\"city\":\"Bangalore\",\"district\":\"Bangalore\",
\"state\":\"Karnataka\",\"country\":\"India\",\"zip\":\"560004\",\"addressType\"
:\"BRANCH\",\"defaultAddress\":false}" http://localhost:20080/organization-api/o
rganization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/headoffice/to
* Adding handle: conn: 0x90d368
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x90d368) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> PUT /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/headof
fice/to HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 239
>
* upload completely sent off: 239 out of 239 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 12:12:52 GMT
<
{"uid":"13c7abaf-bb24-4ab2-bfe9-a112d847226a","passive":false,"code":"70712c62-7
6fc-42fb-9ed7-034322c58e5d","name":"ABCBank","description":"3a2ef8b2-beb3-40a3-a
edb-905c9c5a2346","website":"d691807b-8e6a-461a-ad5e-c08ccf6eb421","image":"1c01
9ec6-a349-41ac-b2f0-a18c81c2b343","addresses":[{"passive":false,"name":"MMP","bu
ilding":"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"Bangalo
re","district":"Bangalore","state":"Karnataka","country":"India","zip":"560004",
"addressType":"HEAD_OFFICE","defaultAddress":true},{"passive":false,"name":"MMP"
,"building":"XYZ Complex","street":"KR Road","region":"Basavanagudi","city":"Ban
galore","district":"Bangalore","state":"Karnataka","country":"India","zip":"5600
04","addressType":"HEAD_OFFICE","defaultAddress":false}],"currencies":[{"passive
":false,"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit110","imag
e":"Image","currencyType":"BASE"}],"timezones":[{"passive":false,"name":"GMT","a
bbreviation":"Greenwich","utcOffset":0,"image":"image","timezoneType":"DEFAULT"}
],"contactPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","bir
thDay":1430222582000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":
"PERSONAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContact
Person":true},{"passive":false,"firstName":"Syed","lastName":"Sadath","birthDay"
:1430222508000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com":"PERSO
NAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultContactPerson
":false}],"phones":[{"passive":false,"number":1430222805220,"extension":-1304348
,"phoneType":"HOME","defaultPhone":true,"defaultContactNumber":true},{"passive":
false,"number":1430222633695,"extension":-1475873,"phoneType":"HOME","defaultPho
ne":false,"defaultContactNumber":false}],"emails":[{"passive":false,"email":"xyz
@gmail.com","emailType":"BUSINESS","defaultEmail":false}],"organizationUnits":[{
"passive":false,"name":"Yorkshire ","description":"86f7f4dc-8e7e-44fd-968c-e0d5e
d05ef54","organizationFunctions":["PURCHASE","SALES"],"addresses":[{"passive":fa
lse,"name":"MMP","building":"XYZ Complex","street":"KR Road","region":"Basavanag
udi","city":"Bangalore","district":"Bangalore","state":"Karnataka","country":"In
dia","zip":"560004","addressType":"BRANCH","defaultAddress":false},{"passive":fa
lse,"name":"MMPBV","building":"Vlasveen","street":"9301PS","region":"Roden","cit
y":"Roden","district":"Roden","state":"Roden","country":"NL","zip":"9301PS","add
ressType":"HEAD_OFFICE","defaultAddress":false}],"contactPersons":[{"passive":fa
lse,"firstName":"Syed","lastName":"Sadath","birthDay":1430307967000,"gender":"MA
LE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"9898988889
888":"MOBILE"},"personTypes":[],"defaultContactPerson":false}],"phones":[{"passi
ve":false,"number":1430307967197,"extension":83857629,"phoneType":"HOME","defaul
tPhone":false,"defaultContactNumber":false}],"emails":[{"passive":false,"email":
"64fe23d3-91f8-4f0e-90d8-9a9d4a415fb2","emailType":"BUSINESS","defaultEmail":fal
se}],"departments":[{"passive":false,"name":"Loan","description":"Accountdesc"}]
,"businessLines":[{"passive":false,"name":"Business Line1","description":"Busine
ss line description"}],"children":[{"passive":false,"name":"Yorkshire","descript
ion":"c10ada66-224b-44c9-95a4-ddd69b40c9e9","organizationFunctions":["PURCHASE",
"SALES"],"addresses":[{"passive":false,"name":"MMPBV","building":"Vlasveen","str
eet":"9301PS","region":"Roden","city":"Roden","district":"Roden","state":"Roden"
,"country":"NL","zip":"9301PS","addressType":"HEAD_OFFICE","defaultAddress":fals
e},{"passive":false,"name":"MMP","building":"XYZ Complex","street":"KR Road","re
gion":"Basavanagudi","city":"Bangalore","district":"Bangalore","state":"Karnatak
a","country":"India","zip":"560004","addressType":"BRANCH","defaultAddress":fals
e}],"contactPersons":[{"passive":false,"firstName":"Syed","lastName":"Sadath","b
irthDay":1430308269000,"gender":"MALE","image":"Image","emails":{"sadath@mmp.com
":"PERSONAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"defaultConta
ctPerson":false}],"phones":[{"passive":false,"number":1430308269831,"extension":
84160263,"phoneType":"HOME","defaultPhone":false,"defaultContactNumber":false}],
"emails":[{"passive":false,"email":"a26204c9-2cf6-44ca-8393-0650484d6800","email
Type":"BUSINESS","defaultEmail":false}],"departments":[{"passive":false,"name":"
Loan","description":"Accountdesc"}],"businessLines":[{"passive":false,"name":"Bu
siness Line1","description":"Business line description"}],"children":[]}]}]}* Co
nnection #0 to host localhost left intact
$
```

###Find Base Currencies

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X GET -d "{\"pas
sive\":false,\"name\":\"INR\",\"iso4217Code\":\"iso4217code\",\"subUnit110\":\"s
ubunit110\",\"image\":\"Image\",\"currencyType\":\"BASE\"}" http://localhost:200
80/organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/currencies
/base
* Adding handle: conn: 0x20ed178
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x20ed178) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> GET /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/curren
cies/base HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 122
>
* upload completely sent off: 122 out of 122 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 12:16:28 GMT
<
[{"passive":false,"name":"INR","iso4217Code":"iso4217code","subUnit110":"subunit
110","image":"Image","currencyType":"BASE"}]* Connection #0 to host localhost left intact
$
```

###Find Organization Units

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X GET -d "{\"pas
sive\":false,\"name\":\"Yorkshire\",\"description\":\"0a9d38c1-d013-4fcd-9045-51
8379eb32b9\",\"organizationFunctions\":[\"SALES\",\"PURCHASE\"],\"addresses\":[{
\"passive\":false,\"name\":\"MMP\",\"building\":\"XYZ Complex\",\"street\":\"KR
Road\",\"region\":\"Basavanagudi\",\"city\":\"Bangalore\",\"district\":\"Bangalo
re\",\"state\":\"Karnataka\",\"country\":\"India\",\"zip\":\"560004\",\"addressT
ype\":\"BRANCH\",\"defaultAddress\":false},{\"passive\":false,\"name\":\"MMPBV\"
,\"building\":\"Vlasveen\",\"street\":\"9301 PS\",\"region\":\"Roden\",\"city\":
\"Roden\",\"district\":\"Roden\",\"state\":\"Roden\",\"country\":\"NL\",\"zip\":
\"9301 PS\",\"addressType\":\"HEAD_OFFICE\",\"defaultAddress\":false}],\"contact
Persons\":[{\"passive\":false,\"firstName\":\"Syed\",\"lastName\":\"Sadath\",\"b
irthDay\":1430308585566,\"gender\":\"MALE\",\"image\":\"Image\",\"emails\":{\"sa
dath@mmp.com\":\"PERSONAL\"},\"phones\":{\"9898988889888\":\"MOBILE\"},\"personT
ypes\":[],\"defaultContactPerson\":false}],\"phones\":[{\"passive\":false,\"numb
er\":1430308585569,\"extension\":84476000,\"phoneType\":\"HOME\",\"defaultPhone\
":false,\"defaultContactNumber\":false}],\"emails\":[{\"passive\":false,\"email\
":\"xyz@gmail.com\",\"emailType\":\"BUSINESS\",\"defaultEmail\":false}],\"depart
ments\":[{\"passive\":false,\"name\":\"Loan\",\"description\":\"Account desc\"}]
,\"businessLines\":[{\"passive\":false,\"name\":\"Business Line1\",\"description
\":\"Business line description\"}],\"children\":[]}" http://localhost:20080/orga
nization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/organizationunits

* Adding handle: conn: 0x20be848
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x20be848) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> GET /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/organi
zationunits HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 1297
> Expect: 100-continue
>
< HTTP/1.1 100 Continue
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 12:19:54 GMT
<
[{"uid":"5e413381-3228-4e84-9714-d542cf350492","passive":false,"name":"Yorkshire
 ","description":"86f7f4dc-8e7e-44fd-968c-e0d5ed05ef54","organizationFunctions":
["PURCHASE","SALES"],"addresses":[{"passive":false,"name":"MMP","building":"XYZ
Complex","street":"KR Road","region":"Basavanagudi","city":"Bangalore","district
":"Bangalore","state":"Karnataka","country":"India","zip":"560004","addressType"
:"BRANCH","defaultAddress":false},{"passive":false,"name":"MMPBV","building":"Vl
asveen","street":"9301PS","region":"Roden","city":"Roden","district":"Roden","st
ate":"Roden","country":"NL","zip":"9301PS","addressType":"HEAD_OFFICE","defaultA
ddress":false}],"contactPersons":[{"passive":false,"firstName":"Syed","lastName"
:"Sadath","birthDay":1430307967000,"gender":"MALE","image":"Image","emails":{"sa
dath@mmp.com":"PERSONAL"},"phones":{"9898988889888":"MOBILE"},"personTypes":[],"
defaultContactPerson":false}],"phones":[{"passive":false,"number":1430307967197,
"extension":83857629,"phoneType":"HOME","defaultPhone":false,"defaultContactNumb
er":false}],"emails":[{"passive":false,"email":"64fe23d3-91f8-4f0e-90d8-9a9d4a41
5fb2","emailType":"BUSINESS","defaultEmail":false}],"departments":[{"passive":fa
lse,"name":"Loan","description":"Accountdesc"}],"businessLines":[{"passive":fals
e,"name":"Business Line1","description":"Business line description"}],"children"
:[{"passive":false,"name":"Yorkshire","description":"c10ada66-224b-44c9-95a4-ddd
69b40c9e9","organizationFunctions":["PURCHASE","SALES"],"addresses":[{"passive":
false,"name":"MMP","building":"XYZ Complex","street":"KR Road","region":"Basavan
agudi","city":"Bangalore","district":"Bangalore","state":"Karnataka","country":"
India","zip":"560004","addressType":"BRANCH","defaultAddress":false},{"passive":
false,"name":"MMPBV","building":"Vlasveen","street":"9301PS","region":"Roden","c
ity":"Roden","district":"Roden","state":"Roden","country":"NL","zip":"9301PS","a
ddressType":"HEAD_OFFICE","defaultAddress":false}],"contactPersons":[{"passive":
false,"firstName":"Syed","lastName":"Sadath","birthDay":1430308269000,"gender":"
MALE","image":"Image","emails":{"sadath@mmp.com":"PERSONAL"},"phones":{"98989888
89888":"MOBILE"},"personTypes":[],"defaultContactPerson":false}],"phones":[{"pas
sive":false,"number":1430308269831,"extension":84160263,"phoneType":"HOME","defa
ultPhone":false,"defaultContactNumber":false}],"emails":[{"passive":false,"email
":"a26204c9-2cf6-44ca-8393-0650484d6800","emailType":"BUSINESS","defaultEmail":f
alse}],"departments":[{"passive":false,"name":"Loan","description":"Accountdesc"
}],"businessLines":[{"passive":false,"name":"Business Line1","description":"Busi
ness line description"}],"children":[]}]}]* Connection #0 to host localhost left intact
$
```

###Find Contact Numbers

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X GET -d "{\"pas
sive\":false,\"number\":1430223263871,\"extension\":-845697,\"phoneType\":\"HOME
\",\"defaultPhone\":false,\"defaultContactNumber\":false}" http://localhost:2008
0/organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/contactnumb
ers
* Adding handle: conn: 0x9ed168
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x9ed168) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> GET /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/contac
tnumbers HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 129
>
* upload completely sent off: 129 out of 129 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 12:22:32 GMT
<
[{"passive":false,"number":1430222805220,"extension":-1304348,"phoneType":"HOME"
,"defaultPhone":true,"defaultContactNumber":true},{"passive":false,"number":1430
222633695,"extension":-1475873,"phoneType":"HOME","defaultPhone":false,"defaultC
ontactNumber":false}]* Connection #0 to host localhost left intact
$
```

###Find Emails

Summary to be added.
```
$curl -v -H "Content-Type: application/json" -X GET -d "{\"pas
sive\":false,\"email\":\"643a697b-bda4-4918-a91d-659af95c40cb\",\"emailType\":\"
BUSINESS\",\"defaultEmail\":false}" http://localhost:20080/organization-api/orga
nization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/emails
* Adding handle: conn: 0x9ed0c0
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x9ed0c0) send_pipe: 1, recv_pipe: 0
* About to connect() to localhost port 20080 (#0)
*   Trying ::1...
* Connected to localhost (::1) port 20080 (#0)
> GET /organization-api/organization/13c7abaf-bb24-4ab2-bfe9-a112d847226a/emails
 HTTP/1.1
> User-Agent: curl/7.30.0
> Host: localhost:20080
> Accept: */*
> Content-Type: application/json
> Content-Length: 108
>
* upload completely sent off: 108 out of 108 bytes
< HTTP/1.1 200 OK
* Server Apache-Coyote/1.1 is not blacklisted
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 13 Jun 2015 12:25:45 GMT
<
[{"passive":false,"email":"xyz@gmail.com","emailType":"BUSINESS","defaultEmail":
false}]* Connection #0 to host localhost left intact
$
```