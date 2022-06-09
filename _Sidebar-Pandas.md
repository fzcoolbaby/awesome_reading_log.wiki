# 抽样
import pandas as pd
df = pd.DataFrame({"x":[1,3,4,5,6,7,8,84,4,76]})
df.sample(n = 5,replace = True)
df.sample(frac = 0.3,replace = False)