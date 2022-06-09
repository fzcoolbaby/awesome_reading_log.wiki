#  抽样
import pandas as pd

tt = pd.DataFrame({"x":[2,3,4,5,6,7,87]})

tt.sample(n = 3,replace = True)

tt.sample(frac = 0.2,replace = False)

# 聚合重命名的几种方法
## rename

df.groupby("gender",as_index=False).agg({"user":"count"}).rename(columns = {"user":"user_count"})

## agg(’new列名‘=(’列名‘, ’统计方法‘))，注意是括号()，as_index须为True，即作为索引返回。
df.groupby("gender",as_index=False).agg(user_count = ("user","count"))

##  groupby(as_index=False)['列名']的方式，注意这种方式as_index须为False。
df.groupby("gender",as_index=False)["user_count"].agg({"user":"count"})