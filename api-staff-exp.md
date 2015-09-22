### 保存接口：
* http://localhost:3000/staff/exp/save
* post
* 参数
```
{
  "data": {
    "beginDate": "beginDate",
    "endDate": "endDate",
    "company": "company",
    "place": "place",
    "salary": "salary",
    "ensureManName": "ensureManName",
    "ensureManPhone": "ensureManPhone",
    "desc": "desc"
  }
}
```

### demo接口：
* http://localhost:3000/staff/exp/demo
* get
* params:
```
{
  "data": {
    "beginDate": "beginDate",
    "endDate": "endDate",
    "company": "company",
    "place": "place",
    "salary": "salary",
    "ensureManName": "ensureManName",
    "ensureManPhone": "ensureManPhone",
    "desc": "desc"
  }
}
```
### 查找接口：
* http://localhost:3000/staff/exp/13216125901
* get
* params:
```
{
  "data": {
    "beginDate": "beginDate",
    "endDate": "endDate",
    "company": "company",
    "place": "place",
    "salary": "salary",
    "ensureManName": "ensureManName",
    "ensureManPhone": "ensureManPhone",
    "desc": "desc"
  }
}
```