1. Create a new class of your db driver at `db_driver/`.
2. Inherit and implement the class functions of `DBDriverInterface` from `db_driver/insterfaces/interface_db_driver.py`.
3. Add to the `get_current_db_driver` function at the `__init__.py` file the return of the function by checking the `db_name` from environment variable.