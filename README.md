**df.select(
    "emp_name",
    "salary",
    when(col("salary") >= 60000, "High Salary")
    .when(col("salary") >= 50000, "Medium Salary")
    .otherwise("Low Salary")
    .alias("salary_category")
).show()**

WINDOW FUNCTIONS::

----ROW_NUMBER()-----

from pyspark.sql.window import Window

**df.withColumn('rowCol',row_number().over(Window.orderBy('Item_Identifier'))).display()**
     
RANK VS DENSE RANK

**df.withColumn('rank',rank().over(Window.orderBy(col('Item_Identifier').desc())))\
        .withColumn('denseRank',dense_rank().over(Window.orderBy(col('Item_Identifier').desc()))).display()**
     

