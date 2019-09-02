### 1. ExpressionUtil：是整个Dapper.Linq的核心类。整个负责整个框架表达式的解析工作。

``` C#

 //常量
 Expression<Func<User, bool>> expression1 = s => s.Id == 1;
 //变量
 var id = 10;
 Expression<Func<User, bool>> expression2 = s => s.Id == id;
 //多级变量:支持n级别访问
 Expression<Func<User, bool>> expression3 = s => s.CreateTime == DateTime.Now.Date;
 //函数：性能较差不推荐
 Expression<Func<User, bool>> expression4 = s => s.CreateTime == DateTime.Now.AddDays(1);
 //解析
 var param = new Dictionary<string, object>();
 var sql = ExpressionUtil.BuildExpression(expression1, param);

```
### 2. Operator：中定义了数据库操作符：like、in、regexp...。

| dbms| dapper.linq |
| :-----:| :----: | 
| like | Contains、EndsWith、StartsWith |
| betweent| Between |
| in | in |
| any| Any |
| all| All |
| exists | Exists |
| regexp | Regexp |
| is null| IsNull|


