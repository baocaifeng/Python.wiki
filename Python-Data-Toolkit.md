# Conda 环境打包迁移及部署
在联网的机器上准备好需要的python虚拟环境，如果是base环境，要clone出来，因为base不能被打包迁移，
然后安装打包工具，进行打包
~~~
conda install -c conda-forge conda-pack
conda create --clone base -n <env_name>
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

# 基础版 python data toolkit
- 通常数据获取方式：数据库，文件，网页

## 1. 常用的常见的数据库的python驱动安装
- 【开源轻量数据库】Sqlite3：内置
- 【开源关系型数据库】MySQL： pymysql
- 【开源关系型数据库】PostgreSQL：psycopg2
- 【商业关系型数据库】SQL Server：pymssql
- 【商业关系型数据库】Oracle：cx_oracle
- 【万能ODBC驱动】pyodbc

~~~
conda install -c anaconda pymssql
conda install -c anaconda psycopg2
conda install -c anaconda pymysql
conda install -c conda-forge cx_oracle
conda install -c anaconda pyodbc
~~~

## 2. 常用的常见的数据文件格式解析器安装
- 【PDF 处理工具】：pdfplumber （其中已经包括了pdfminer, pdfminer.six）
- 【Excel 处理工具】：xlrd （已经封装进pandas，不需要单独安装）
- 【XML 处理工具】：xmltodict，lxml（其中lxml容易造成多个依赖冲突， 非必要不建议搭配安装进工具集，需要实验解决冲突）
- 【JSON 处理工具】：内置
- 【INI 处理工具】：内置

~~~
conda install -c anaconda xmltodict
conda install -c conda-forge pdfplumber
~~~

## 3. 常用的常见的网页爬虫框架
- 【urllib3】：内置
- 【requests】：Http请求，内置
- 【BeautifulSoup4】：简单
- 【Scrapy】：进阶

~~~
conda install -c anaconda beautifulsoup4
conda install -c conda-forge scrapy
~~~

- 数据类型：数值型，文本型，图片
（视频音频流媒体数据，属于进阶的，特殊需求特殊对待）

## 1. 数据处理
- 【pandas】：基础
- 【numpy】：基础
- 【scipy】：基础
- 【matplotlib】：基础

~~~
conda install -c conda-forge scipy
conda install -c conda-forge pandas
conda install -c conda-forge numpy
conda install -c conda-forge matplotlib
~~~

## 2. 数据可视化
- 【Dash】：基础

~~~
conda install -c plotly jupyter-dash
~~~


## 3. 文档生成器
- 【docx】：支持office word布局，常用于生成数据库交付文档
- 【sphinx】：利用注释自动生成文档，常用于代码文档生成
~~~
conda install -c conda-forge python-docx
conda install -c conda-forge sphinx
~~~

## 4. 关于优化和加速
- 【cyhon】：python 的超集，可以用来加速和优化代码

~~~
conda install cython
~~~

## 5. 数据科学，数据处理高阶版
- 【scikit-optimize】
- 【scikit-learn】
- 【scikit-image】

~~~
conda install -c conda-forge scikit-optimize
conda install -c conda-forge scikit-learn
conda install -c conda-forge scikit-image
~~~

## 6. 机器学习，神经网络，图片处理，自然语言处理
- 【keras】
- 【pytorch】
- 【tensorflow】

~~~
conda install -c conda-forge keras
conda install -c conda-forge pytorch
conda install -c conda-forge tensorflow
~~~

## 7. 线性规划，大规模线性求解器 （难度较高， 方向小众，内容较深，和实际问题密切相关）
combinatorial optimization problems， linear programming solver
-【or-tools】：google开源求解器

~~~
conda install -c conda-forge ortools-python
~~~

## 8. 开源图片文字识别
Install tesseract ocr firsr
~~~
conda install pytesseract
~~~