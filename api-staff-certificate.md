### 保存接口：
* http://localhost:3000/staff/certificate/save
* post
* 参数
```
{
  "data": {
      "imgPath": "imgPath",
      "name": "name",
      "org": "org",
      "sendTime": "sendTime"
  }
}
```

### demo接口：
* http://localhost:3000/staff/certificate/demo
* get
* params:
```
{
  "data": [
    {
      "imgPath": "imgPath",
      "name": "name",
      "org": "org",
      "sendTime": "sendTime"
    },
    {
      "imgPath": "imgPath",
      "name": "name",
      "org": "org",
      "sendTime": "sendTime"
    },
    {
      "imgPath": "imgPath",
      "name": "name",
      "org": "org",
      "sendTime": "sendTime"
    }
  ]
}
```
### 查找接口：
* http://localhost:3000/staff/certificate/13216125901
* get
* params:
```
{
  "data": {
      "imgPath": "imgPath",
      "name": "name",
      "org": "org",
      "sendTime": "sendTime"
  }
}
```