ZkControlCenter：对日常zk状态监控
目的：
1、在日常工作中，依赖zookeeper的地方比较多，通过命令行的方式去进行管理比较麻烦，正好有点空闲时间，可以写一个简单的web管理，方便项目组对zookeeper以比较直观的方式管理；
2、为了部署方便、独立，工程除了对zookeeper进行管理，不做额外的事情；
3、在zookeeper开启jmx远程访问的情况下，系统部分监控通过JMX来实现，具体可参考[Zookeeper JMX监控](http://zookeeper.apache.org/doc/r3.4.6/zookeeperJMX.html)