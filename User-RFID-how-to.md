Add key to your user:
```
POST https://membership.vanhack.ca/services/web/KeyService1.svc/GenerateUserKey
{
  "userid": ###,
  "type": "rfid",
  "value": "##:##:##:##:##:##:##"
  "notes": "mah crud"
}
```
OR
```
GET https://membership.vanhack.ca/services/web/KeyService1.svc/GenerateUserKey?userid=###&type=rfid&value=##:##:##:##:##:##&notes=mah%20crud
```
response:
```
{
  "id":###,
  "userid":###,
  "type":"rfid",
  "key":"0f:0f:0f:0f:0f:0f",
  "created":"2020-12-02 14:29:02",
  "notes":"mah crud",
  "expires":null,
  "privileges":[]
}
```


Update key privileges:
```
POST https://membership.vanhack.ca/services/web/KeyService1.svc/PutKeyPrivileges
{
  "keyid": ###,
  "privileges": ["inherit"]
}
```
OR
```
GET https://membership.vanhack.ca/services/web/KeyService1.svc/PutKeyPrivileges?keyid=###&privileges=inherit
```
response
```
null
```

Get key details:
```
GET https://membership.vanhack.ca/services/web/KeyService1.svc/GetKey?keyid=###
```

