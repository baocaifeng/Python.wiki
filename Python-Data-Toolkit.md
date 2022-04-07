# Conda 环境打包迁移及部署
在联网的机器上准备好需要的python虚拟环境
打包
~~~
conda install -c conda-forge conda-pack
conda pack -n <env_name> -o output.tar.gz
~~~

复制压缩文件到不联网的新机器上
将压缩文件解压到 **/anaconda/envs/** 或者 **/miniconda/envs/** 下面
~~~
tar -xzvf output.tar.gz -C /anaconda/envs/<new_env_name>
conda env list
~~~

# 数据库的连接方式：直接连接数据库和使用ODBC连接数据库
- 直接连接数据库的方式主要是通过COBOL，PL/SQL，Transact-SQL 等方式连接数据库。优点是运行性能高，可以使用DBMS提供的一些特殊功能。缺点是通用性差

- ODBC是为Windows应用程序访问数据库提供的一组接口。优点是灵活性，通过改变驱动和连接方式可以使用不同的数据库。缺点是性能差。
使用ODBC连接方式实现ETL的话，在ETL程序至少有两层，分别是ODBC Manager层和ODBC Driver层。