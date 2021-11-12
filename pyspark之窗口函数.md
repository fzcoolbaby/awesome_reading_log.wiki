# 导入函数
from pyspark.sql import Window

window = Window..partitionBy("store_id").orderBy("date").rowsBetween(Window.unboundedPreceding, Window.currentRow)

partitionBy:分组

orderBy：排序

rowsBetween：20 preceding and 100 following

             行数选择

                     rowsBetween(x, y)

                     Window.unboundedPreceding 表示当前行之前的无限行

                     Window.currentRow 表示当前行

                     Window.unboundedFollowing 表示当前行之后的无限行

                     rowsBetween(-1,1) ： 函数作用范围为当前行的上一行至下一行