#  抽样
import pandas as pd

tt = pd.DataFrame({"x":[2,3,4,5,6,7,87]})

tt.sample(n = 3,replace = True)

tt.sample(frac = 0.2,replace = False)