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

