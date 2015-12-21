1. MongoDB 将数据存储为一个文档，数据结构由键值(key=>value)对组成。MongoDB 文档类似于 JSON 对象。字段值可以包含其他文档，数组及文档数组。  
2. MongoDB术语概念  
database 数据库  
collection 数据表、集合  
document 行  
filed 字段  
index 索引  
primary key 主键（MongoDB自动将_id设置为主键）  
3. MongoDB shell 
运行bin目录下的mongo(客户端),前提是打开服务。  
"show dbs" 命令可以显示所有数据的列表。  
执行 "db" 命令可以显示当前数据库对象或集合 db  
运行"use"命令，可以连接到一个指定的数据库 use local  
4. 文档 文档是mongodb中的最核心的概念，是其核心单元，我们可以将文档类比成关系型数据库中的每一行数据。  
_文档中的键/值对是有序的_  
_文档中的值不仅可以是在双引号里面的字符串，还可以是其他几种数据类型（甚至可以是整个嵌入的文档)_  
_MongoDB区分类型和大小写_  
_MongoDB的文档不能有重复的键_  
_文档的键是字符串。除了少数例外情况，键可以使用任意UTF-8字符_  
5. 集合  
集合就是一组文档的组合。如果将文档类比成数据库中的行，那么集合就可以类比成数据库的表。  
在mongodb中的集合是无模式的，也就是说集合中存储的文档的结构可以是不同的，比如下面的两个文档可以同时存入到一个集合中：  
{"name":"mengxiangyue"}  
{"Name":"mengxiangyue","sex":"nan"}  
当第一个文档插入时，集合就会被创建。  
db.col.insert({test:'test'})会创建col集合，并插入文档{test:'test'}  
db.col.findOne()用于查询  
6. MongoDB类型  
String Integer Boolean Double Min/Max keys（将一个值与 BSON（二进制的 JSON）元素的最低值和最高值相对比。）  
Arrays、Timestamp、Object、Null、Symbol符号、Object ID 对象ID，用于创建文档的ID、Binary Data二进制数据、Code 代码类型、Regular expression 正则表达式  

7. 连接数据库  
mongodb://localhost/session  
mongodb://admin:123456@localhost/ 
 
8. 创建数据库  
use DATABASE_NAME，MongoDB shell下如果已经存在会切换到该数据库下 
 
9. 删除数据库  
db.dropDatabase()  

10. 插入文档（行）  
db.COLLECTION_NAME.insert(document)  
`db.col.insert({title: 'MongoDB 教程',   `  
    `description: 'MongoDB 是一个 Nosql 数据库',  `  
    `by: '菜鸟教程',`  
    `url: 'http://www.runoob.com',`  
    `tags: ['mongodb', 'database', 'NoSQL'],`  
    `likes: 100`  
`})`  

db.col.find() 用于查看col集合内的数据记录  
插入文档你也可以使用 db.col.save(document) 命令。如果不指定 _id 字段 save() 方法类似于 insert() 方法。如果指定 _id 字段，则会更新该 _id 的数据。  