# 安装方法
1. 准备纯净的ubuntu server 19.04
2. 下载文件包,解压到一个目录
3. `cp customize.example.py customize.py`
4. `vi customize.py`
按实际情况修改 管理员邮箱,基础目录,基础目录所在磁盘
5. 进入gpanel目录执行命令
```
./install/ubuntu_19.04.sh
./cronadd.sh
./dev_run.sh
```
6. 访问网址 `http://IP:8888/`
# 注意事项
1. 安装完成后,不可移动gpanel目录.
2. 配置完成后,可以关掉gpanel,无需长期运行.可以仅在需要修改网站时运行`./dev_run.sh`开启,以节省系统资源.