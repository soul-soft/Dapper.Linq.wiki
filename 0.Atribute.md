### 1. TableAttribute

|  属性  |  说明  |
| :----: | :---- |
| Name | 用于数据库表名与C#类名进行映射 |

``` C#
  [Table(`mysql`)]//mysql
  [Table('mysql')]//sqlserver
```
### 2. ColumnAttribute

|  属性  |  说明  |
| :----: |:---- |
| Name | 用于数据库字段名与C#字段名进行映射 |
| Key | 设置列的约束，目前只支持主键约束(设置成主键约束的列修改时默认根据主键字段更新)|
| IsColumn | 如果为false将认为数据库中没有该字段，不会出现在sql中 |
| IsIdentity | 如果为true则新增时该字段不会出现在新增字段列表中（不会显示的向该字段设置任何值） |

``` C#
  [Column(`id`,ColumnKey.Primary,true,true)]//主键字段，并且是标识字段
  [Column(`nick_name`,ColumnKey.None,false,true)]//普通列
  [Column(`head_img`)]//普通列
```

### 3. FunctionAttribute
    对于普通的数据库函数，能用C#函数原型进行声明的这里函数，可以进行自定义，列举如下：
``` C#
 public static class MySqlFun
 {              
     [Function]
     public static DateTime? DATE(DateTime? dateTime)
     {
         return dateTime;
     }    
     [Function]
     public static T2 IF<T1,T2>(Expression<Func<T1, bool>> expression, T2 val1, T2 val2)
     {
         return default;
     }
     [Function]
     public static DateTime NOW()
     {
         return default;
     }
     [Function]
     public static DateTime RAND()
     {
         return default;
     }
     [Function]
     public static T IFNULL<T>(object expr1, T expr2)
     {
         return default;
     }
     [Function]
     public static T COUNT<T>(T val)
     {
         return default;
     }    
     [Function]
     public static T SUM<T>(T val)
     {
         return default;
     }         
     [Function]
     public static T MAX<T>(T val)
     {
         return default;
     }               
     [Function]
     public static T DISTINCT<T>(T val)
     {
         return default;
     }
     [Function]
     public static string JSON_ARRAY_APPEND(string column, string path, object jsonValue)
     {
         return default(string);
     }
     [Function]
     public static string JSON_ARRAY_INSERT(string column, string path, object value)
     {
         return default(string);
     }
     [Function]
     public static string JSON_SET(string column, string path, object jsonValue)
     {
         return default(string);
     }
     [Function]
     public static string JSON_REMOVE(string column, string path)
     {
         return default(string);
     }
     [Function]
     public static string JSON_UNQUOTE(string column)
     {
         return default(string);
     }
     [Function]
     public static object JSON_QUOTE(string column)
     {
         return default(string);
     }

```