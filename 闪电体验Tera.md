为了最快速度体验Tera, Tera提供一个OneBox方式布署，利用本地存储代替DFS，单机多进程运行master、tabletnode。此模式下可正常使用tera的全部功能，包括（不限于）：
* 表格新建、载入、卸载、schema修改、删除等
* 数据写入、删除、随机读、顺序读等、多版本控制等
* 数据分片分裂、合并、负载均衡等

## 体验之前：
要先完成如下两项工作：
* **Tera编译通过**（以生成tera_main, teracli两个二进制文件为准）
* **拥有一个zookeeper环境**（单机即可）

## 布署Tera
1. 在zk上创建一个Tera根节点，其下增加4个子节点：**root_table，master-lock，ts，kick**
2. 修改 

## 体验开始！