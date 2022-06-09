#  抽样
import pandas as pd

tt = pd.DataFrame({"x":[2,3,4,5,6,7,87]})

tt.sample(n = 3,replace = True)

tt.sample(frac = 0.2,replace = False)

# 聚合重命名的几种方法
1. rename

df.groupby("gender",as_index=False).agg({"user":"count"}).rename(columns = {"user":"user_count"})

df.groupby("gender",as_index=False).agg(user_count = ("user","count"))

df.groupby("gender",as_index=False)["user_count"].agg({"user":"count"})