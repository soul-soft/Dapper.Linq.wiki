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