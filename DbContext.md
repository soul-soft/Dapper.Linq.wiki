### 1. IDbContext
    对数据库连接对象的包装，关联数据库连接对象事物对象，并对外提供opend,commint,rollback方法来方便地操纵他们。
### 2. DbContext
    Dapper.Linq的基本实现，其中包含dapper的Execute和Query以及返回一个IQuerbable的dapper.linq实现。
### 3. DbContextProxy
    是对DbContext对象的静态代理对象，用于记录耗时、sql、参数。
### 4. DbContextFacotry
    用于简化连接的配置，和DbContext对象的获取，你可以自行封装一个。