* ### 1. 采用三层架构设计，我们将业务划分为
* 表现层 :封装和用户或者其它系统交互（例如：浏览器）。
* 应用逻辑层 :组成业务逻辑，进新数据的加工处理。
* 数据层 :进新数据的封装持久存储。

***
>     使用3层架构的设计的好处是松耦合，这样当局部变化的时候全局的功能几乎不受影响，同时也让代码更易维护，各个模块的可扩展性也变得更好。
>     但我们在用心设计各个模块的时候就会增加了更多的不必要的复杂性，各个模块相互独立这样的话我们就会增加更多故障点。
* 简单的图示表示这三层功能的划分
* ![arch](https://github.com/15130140362/savePictureAndOther/blob/master/picture/%E4%B8%89%E5%B1%82%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1.png)
* view:使用Tymeleaf模板引擎渲染，负责展示基本界面。
controller：处理跳转和响应，处理http请求
model（JavaBean）：由一些具有私有属性的Java类组成，对外提供get和set方法。JavaBean负责数据，负责处理视图层和业务逻辑之间的通信。
service；业务处理类，对数据进行一些预处理。
DAO：数据访问层，JDBC调用存储过程，从数据库（DataBase）那里获取到数据，再封装到Model实体类中去。 

* ![应用框架设计](https://github.com/15130140362/savePictureAndOther/blob/master/picture/web%E5%BA%94%E7%94%A8%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1.png)