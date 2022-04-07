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