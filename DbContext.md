1. IDbContext是对数据库连接对象的包装，内联事物对象，对外提供数据库操纵的API。
2. DbContext是Dapper.Linq是基本实现，其中包含dapper的Execute和Query以及返回一个IQuerbable的dapper.linq实现。
3. DbContextProxy是对DbContext对象的静态代理对象，用于记录耗时、sql、参数。