### 1. 指定更新条件删除

``` C#
 using (var context = DbContextFactory.GetDbContext())
 {
     var row = context.From<User>()
         .Where(a => a.Id == 12)
         .Delete();
 }

//DELETE FROM user WHERE (id = 12)
```

### 2. 根据子查询

``` C#
using (var context = DbContextFactory.GetDbContext())
{
    var subquery = new SubQuery<UserParent>()
        .Where(a => a.Uid > 10)
        .Select(s => s.Uid);
        
    var row = context.From<User>()
        .Where(a => Operator.In(a.Id,subquery))
        .Delete();
}

//DELETE FROM user WHERE (id IN (select uid from user_parent where (uid > 10)))
```