import sys
from PyQt6.QtWidgets import (QApplication, QWidget, QVBoxLayout, QLabel,
                             QLineEdit, QPushButton, QMessageBox)
import db
import admin
import manager
import client

# роль из базы -> функция, которая открывает нужное окно
ROLE_WINDOWS = {
    "Администратор": admin.window,
    "Менеджер": manager.window,
    "Авторизированный клиент": client.window,
}


class LoginWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Вход")
        self.resize(280, 200)
        self.opened_windows = []          # чтобы открытые окна не закрывались

        layout = QVBoxLayout(self)

        layout.addWidget(QLabel("Логин"))
        self.login_input = QLineEdit()
        layout.addWidget(self.login_input)

        layout.addWidget(QLabel("Пароль"))
        self.password_input = QLineEdit()
        self.password_input.setEchoMode(QLineEdit.EchoMode.Password)
        layout.addWidget(self.password_input)

        enter_button = QPushButton("Войти")
        enter_button.clicked.connect(self.enter)
        layout.addWidget(enter_button)

        guest_button = QPushButton("Войти как гость")
        guest_button.clicked.connect(self.enter_as_guest)
        layout.addWidget(guest_button)

    def enter(self):
        login = self.login_input.text().strip()
        password = self.password_input.text().strip()
        sql = """
            SELECT users.id, users.fio, role.name AS role
            FROM users
            JOIN role ON role.id = users.role_id
            WHERE users.login = %s AND users.password = %s
        """
        try:
            found = db.query(sql, (login, password))
        except Exception as error:
            QMessageBox.critical(self, "Ошибка базы данных", str(error))
            return
        if not found:
            QMessageBox.critical(self, "Ошибка", "Неверный логин или пароль")
            return
        user = found[0]
        open_window = ROLE_WINDOWS[user["role"]]
        self.open_role_window(open_window, user)

    def enter_as_guest(self):
        guest = {"id": 0, "fio": "Гость", "role": "Гость"}
        self.open_role_window(client.window, guest)

    def open_role_window(self, open_window, user):
        win = open_window(user, self)
        self.opened_windows.append(win)
        win.show()
        self.hide()


app = QApplication(sys.argv)
login_window = LoginWindow()
login_window.show()
sys.exit(app.exec())