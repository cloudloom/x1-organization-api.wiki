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
curl -v  -H "Content-Type: application/json" -X PUT -d  "{\"p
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

    $curl http://localhost:20080/organization/{organizationUid}/
    >
    >
    <
    <
    $

###Add Base Currency

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/basecurrency
    >
    >
    <
    <
    $

###Add Time Zone

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/timezone
    >
    >
    <
    <
    $

###Add Organization Unit Below

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/organizationunit/{parentOrganizationUnitUid}/below
    >
    >
    <
    <
    $

###Add Contact Person

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/contactperson
    >
    >
    <
    <
    $

###Set Default Contact Person

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/contactperson/default
    >
    >
    <
    <
    $

###Add Contact Number

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/contactnumber
    >
    >
    <
    <
    $

###Set Default Contact Number

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/contactnumber/default
    >
    >
    <
    <
    $

###Add Email

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/email
    >
    >
    <
    <
    $

###Set Default Email

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/email/default
    >
    >
    <
    <
    $

###Set Head Office

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/headoffice
    >
    >
    <
    <
    $

###Move Head Office To

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/headoffice/to
    >
    >
    <
    <
    $

###Find Base Currencies

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/currencies/base
    >
    >
    <
    <
    $

###Find Organization Units

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/organizationunits
    >
    >
    <
    <
    $

###Find Contact Numbers

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/contactnumbers
    >
    >
    <
    <
    $

###Find Emails

Summary to be added.

    $curl http://localhost:20080/organization/{organizationUid}/emails
    >
    >
    <
    <
    $