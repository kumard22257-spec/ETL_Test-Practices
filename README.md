df.select(
    "emp_name",
    "salary",
    when(col("salary") >= 60000, "High Salary")
    .when(col("salary") >= 50000, "Medium Salary")
    .otherwise("Low Salary")
    .alias("salary_category")
).show()
