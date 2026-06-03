import pymysql

# Подключение к базе данных
def connect():
    return pymysql.connect(
        host="localhost",
        user="root",
        password="root",          # впиши сюда свой пароль от MySQL
        database="shoes",
        charset="utf8mb4",
        cursorclass=pymysql.cursors.DictCursor)   # строки приходят как словари

# SELECT — вернуть список строк
def query(sql, params=()):
    connection = connect()
    cursor = connection.cursor()
    cursor.execute(sql, params)
    rows = cursor.fetchall()
    connection.close()
    return rows

# INSERT / UPDATE / DELETE — изменить данные
def execute(sql, params=()):
    connection = connect()
    cursor = connection.cursor()
    cursor.execute(sql, params)
    connection.commit()
    connection.close()