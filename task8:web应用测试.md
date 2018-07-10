### junit测试
* 编写测试套件对项目进行基础测试，测试结果如图：
![测试](https://github.com/15130140362/savePictureAndOther/blob/master/webProjectShow/%E6%B5%8B%E8%AF%95.png)
### 功能性测试
[web构建的时候附带功能性测试链接](https://github.com/15130140362/webBigWork/wiki/task7:Web%E5%BA%94%E7%94%A8%E6%9E%84%E5%BB%BA)
### 安全测试
* SQL注入测试
正常进入方式：
![正常进入方式](https://github.com/15130140362/savePictureAndOther/blob/master/webProjectShow/sql%E6%B3%A8%E5%85%A5%E6%AD%A3%E5%B8%B8%E8%BF%9B%E5%85%A5%E6%96%B9%E5%BC%8F.png)
sql注入方式：
![sql注入](https://github.com/15130140362/savePictureAndOther/blob/master/webProjectShow/sql%E6%B3%A8%E5%85%A5%E6%AD%A3%E5%B8%B8%E6%B5%8B%E8%AF%95.png)
修改条件，使得where条件始终为true，从而获取整个表的信息，项目成功预防sql注入攻击。
* 访问权限测试， 每一个url请求都会跳转到/login进行登录
![跳转](https://github.com/15130140362/savePictureAndOther/blob/master/webProjectShow/%E8%B7%B3%E8%BD%AC.png)
* 网页部分功能可见性的测试，例如界面的资源模块
![不可见](https://github.com/15130140362/savePictureAndOther/blob/master/webProjectShow/%E4%B8%8D%E5%8F%AF%E8%A7%81.png)
![可见](https://github.com/15130140362/savePictureAndOther/blob/master/webProjectShow/%E5%8F%AF%E8%A7%81.png)