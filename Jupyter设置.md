# 安装 jupyter
pip install jupyter notebook



# 安装新的python环境
python -m ipykernel install --name xiaomi_pyenv


# 多个结果单个单元一起输出
    from IPython.core.interactiveshell import InteractiveShell 
    InteractiveShell.ast_node_interactivity = "all"
    df.head(3)
    df.tail(3)
    df.shape

# Cell执行时间查询
%%time
for i in range(1000000):
    x = i+1

# Notebook执行shell命令
在cell的前面加入感叹号"!"即可运行shell命令

# 输出所有变量
%whos

# 安装主题
!pip install jupyterthemes

# 更新主题
!pip install --upgrade jupyterthemes

# 配置主题
jt -t monokai -f fira -fs 13 -cellw 90% -ofs 11 -dfs 11 -T -N

-f(字体)  -fs(字体大小) -cellw(占屏比或宽度)  -ofs(输出段的字号)  -T(显示工具栏)  -N(显示自己主机名)

# 代码自动补全
!pip install jupyter_contrib_nbextensions

!jupyter contrib nbextension install --user

!pip install jupyter_nbextensions_configurator

!jupyter nbextensions_configurator enable --user