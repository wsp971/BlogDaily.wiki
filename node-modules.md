### warehouse
一个本地 以json数据来保存数据的 数据库
[地址] ("https://www.npmjs.com/package/warehouse")

---

### 实例：

*  安装：npm install warehouse
 
*  使用：

``` 
 var database=require("warehouse");
     var db=new database();
 var Student=db.model("student",{
  "name": String,
   "age":number,
   "date":{type:Date,Default:Date.now()}
 });
 Student.insert({
  "name":"wsp",
  "age":23
  }).then(function(){
   console.log(Student);
 });
```

[warehouse](https://www.npmjs.com/package/warehouse)
