from PyQt6.QtWidgets import (QWidget, QVBoxLayout, QHBoxLayout, QLabel, QPushButton,
                             QLineEdit, QComboBox, QScrollArea, QFrame, QDialog,
                             QFormLayout, QMessageBox)
from PyQt6.QtGui import QPixmap
from PyQt6.QtCore import Qt
import db


# Карточка товара. По клику вызывает функцию on_click и передаёт ей id товара.
class ProductCard(QFrame):
    def __init__(self, product_id, on_click):
        super().__init__()
        self.product_id = product_id
        self.on_click = on_click

    def mousePressEvent(self, event):
        self.on_click(self.product_id)


def window(user, login):
    win = QWidget()
    win.setWindowTitle("Товары — " + user["role"])
    win.resize(780, 600)
    win.selected_id = None          # какой товар сейчас выбран
    win.sort_order = "id"           # как сортировать список

    main_layout = QVBoxLayout(win)

    # --- Шапка: ФИО пользователя и кнопка выхода ---
    header = QHBoxLayout()
    main_layout.addLayout(header)
    header.addStretch()
    header.addWidget(QLabel(user["fio"]))

    def go_back():
        login.show()
        win.close()

    exit_button = QPushButton("Выход")
    exit_button.clicked.connect(go_back)
    header.addWidget(exit_button)

    # --- Список товаров с прокруткой ---
    scroll = QScrollArea()
    scroll.setWidgetResizable(True)
    list_widget = QWidget()
    list_layout = QVBoxLayout(list_widget)
    list_layout.addStretch()
    scroll.setWidget(list_widget)
    main_layout.addWidget(scroll)

    cards = {}                      # id товара -> карточка

    # Подпись на карточке (чёрный текст, прозрачный фон)
    def make_label(text, bold=False):
        label = QLabel(text)
        style = "color: black; background: transparent;"
        if bold:
            style = style + " font-weight: bold;"
        label.setStyleSheet(style)
        return label

    # Обвести выбранную карточку синей рамкой
    def select_card(product_id):
        win.selected_id = product_id
        for current_id, card in cards.items():
            if current_id == product_id:
                border = "2px solid #1E90FF"
            else:
                border = "1px solid gray"
            card.setStyleSheet(f"#card{current_id} {{ background: {card.color}; border: {border}; }}")

    # Загрузить товары из базы и показать карточки
    def load_products(where="1", params=()):
        # удалить старые карточки (последний элемент списка — растяжка, его не трогаем)
        while list_layout.count() > 1:
            item = list_layout.takeAt(0)
            if item.widget():
                item.widget().deleteLater()
        cards.clear()

        sql = f"""
            SELECT product.id, product.article, product.name, product.description,
                   product.price, product.discount, product.quantity, product.unit, product.photo,
                   category.name AS category,
                   manufacturer.name AS manufacturer,
                   supplier.name AS supplier
            FROM product
            JOIN category ON category.id = product.category_id
            JOIN manufacturer ON manufacturer.id = product.manufacturer_id
            JOIN supplier ON supplier.id = product.supplier_id
            WHERE {where}
            ORDER BY product.{win.sort_order}
        """
        products = db.query(sql, params)

        for product in products:
            product_id = product["id"]

            # цвет фона по правилам задания
            if product["discount"] > 15:
                color = "#2E8B57"           # скидка больше 15%
            elif product["quantity"] == 0:
                color = "#ADD8E6"           # нет на складе
            else:
                color = "white"

            card = ProductCard(product_id, select_card)
            card.color = color
            card.setObjectName(f"card{product_id}")
            card.setStyleSheet(f"#card{product_id} {{ background: {color}; border: 1px solid gray; }}")
            cards[product_id] = card

            card_layout = QHBoxLayout(card)

            # фото (или заглушка picture.png)
            photo = QLabel()
            picture = QPixmap("picture/" + (product["photo"] or ""))
            if picture.isNull():
                picture = QPixmap("picture/picture.png")
            if picture.isNull():
                photo.setText("Фото")
            else:
                photo.setPixmap(picture.scaled(110, 80, Qt.AspectRatioMode.KeepAspectRatio))
            photo.setFixedSize(110, 80)
            photo.setStyleSheet("background: white; border: 1px solid gray;")
            photo.setAlignment(Qt.AlignmentFlag.AlignCenter)
            card_layout.addWidget(photo)

            # текст по центру
            text_layout = QVBoxLayout()
            card_layout.addLayout(text_layout, 1)
            text_layout.addWidget(make_label(product["category"] + " | " + product["name"], bold=True))
            text_layout.addWidget(make_label("Описание товара: " + (product["description"] or "")))
            text_layout.addWidget(make_label("Производитель: " + product["manufacturer"]))
            text_layout.addWidget(make_label("Поставщик: " + product["supplier"]))

            # цена: при скидке старая цена зачёркнута красным, итоговая — чёрная
            if product["discount"] > 0:
                final_price = round(float(product["price"]) * (100 - product["discount"]) / 100, 2)
                price_text = f'Цена: <s style="color:red">{product["price"]}</s> {final_price}'
            else:
                price_text = "Цена: " + str(product["price"])
            text_layout.addWidget(make_label(price_text))

            text_layout.addWidget(make_label("Единица измерения: " + product["unit"]))
            text_layout.addWidget(make_label("Количество на складе: " + str(product["quantity"])))

            # скидка справа
            discount_label = make_label("Действующая\nскидка " + str(product["discount"]) + "%")
            discount_label.setAlignment(Qt.AlignmentFlag.AlignCenter)
            card_layout.addWidget(discount_label)

            # клик по любому тексту тоже выбирает карточку
            for child in card.findChildren(QLabel):
                child.setAttribute(Qt.WidgetAttribute.WA_TransparentForMouseEvents, True)

            list_layout.insertWidget(list_layout.count() - 1, card)

    load_products()

    # ====== БЛОК «ПОИСК / ФИЛЬТР / СОРТИРОВКА» — удалить для роли «Клиент» ======
    toolbar = QHBoxLayout()

    toolbar.addWidget(QLabel("Поиск:"))
    search_input = QLineEdit()
    toolbar.addWidget(search_input)

    supplier_filter = QComboBox()
    supplier_filter.addItem("Все поставщики")
    for supplier_row in db.query("SELECT name FROM supplier"):
        supplier_filter.addItem(supplier_row["name"])
    toolbar.addWidget(supplier_filter)

    # собрать условие WHERE из поиска и фильтра, затем перезагрузить список
    def apply_filters():
        where = "1"
        params = []

        text = search_input.text().strip()
        if text:
            columns = ["product.article", "product.name", "product.description",
                       "category.name", "manufacturer.name", "supplier.name"]
            conditions = [column + " LIKE %s" for column in columns]
            where = where + " AND (" + " OR ".join(conditions) + ")"
            params += ["%" + text + "%"] * len(columns)

        supplier = supplier_filter.currentText()
        if supplier != "Все поставщики":
            where = where + " AND supplier.name = %s"
            params.append(supplier)

        load_products(where, tuple(params))

    def sort_ascending():
        win.sort_order = "quantity ASC"
        apply_filters()

    def sort_descending():
        win.sort_order = "quantity DESC"
        apply_filters()

    sort_up_button = QPushButton("Кол-во ↑")
    sort_up_button.clicked.connect(sort_ascending)
    toolbar.addWidget(sort_up_button)

    sort_down_button = QPushButton("Кол-во ↓")
    sort_down_button.clicked.connect(sort_descending)
    toolbar.addWidget(sort_down_button)

    search_input.textChanged.connect(apply_filters)         # поиск в реальном времени
    supplier_filter.currentTextChanged.connect(apply_filters)

    main_layout.insertLayout(1, toolbar)                    # поставить панель над списком
    # ====== КОНЕЦ БЛОКА ======

    # ====== БЛОК «ДОБАВИТЬ / ИЗМЕНИТЬ / УДАЛИТЬ» — удалить для «Менеджера» и «Клиента» ======
    # Окно формы: product_id=None — добавление, иначе — редактирование
    def open_form(product_id):
        dialog = QDialog(win)
        dialog.setWindowTitle("Товар")
        form = QFormLayout(dialog)

        # справочники для выпадающих списков (название -> id)
        lookups = {
            "category": {row["name"]: row["id"] for row in db.query("SELECT id, name FROM category")},
            "manufacturer": {row["name"]: row["id"] for row in db.query("SELECT id, name FROM manufacturer")},
            "supplier": {row["name"]: row["id"] for row in db.query("SELECT id, name FROM supplier")},
        }

        # поля формы: (подпись, ключ). Если ключ есть в lookups — это выпадающий список
        labels = [("Артикул", "article"), ("Наименование", "name"), ("Категория", "category"),
                  ("Описание", "description"), ("Производитель", "manufacturer"), ("Поставщик", "supplier"),
                  ("Цена", "price"), ("Ед. изм.", "unit"), ("Количество", "quantity"),
                  ("Скидка %", "discount"), ("Фото (файл)", "photo")]
        inputs = {}
        for label, key in labels:
            if key in lookups:
                inputs[key] = QComboBox()
                inputs[key].addItems(list(lookups[key]))
            else:
                inputs[key] = QLineEdit()
            form.addRow(label, inputs[key])
        inputs["unit"].setText("шт.")

        # при редактировании — заполняем поля значениями из базы
        if product_id:
            product = db.query("""
                SELECT product.*, category.name AS category,
                       manufacturer.name AS manufacturer, supplier.name AS supplier
                FROM product
                JOIN category ON category.id = product.category_id
                JOIN manufacturer ON manufacturer.id = product.manufacturer_id
                JOIN supplier ON supplier.id = product.supplier_id
                WHERE product.id = %s
            """, (product_id,))[0]
            for label, key in labels:
                if key in lookups:
                    inputs[key].setCurrentText(product[key])
                else:
                    inputs[key].setText(str(product[key] or ""))
            form.addRow(QLabel("ID: " + str(product_id) + " (только чтение)"))

        # сохранить товар в базу
        def save():
            try:
                price = float(inputs["price"].text().replace(",", "."))
                quantity = int(inputs["quantity"].text())
                discount = int(inputs["discount"].text() or 0)
            except ValueError:
                QMessageBox.critical(dialog, "Ошибка", "Цена, количество и скидка должны быть числами")
                return
            if price < 0 or quantity < 0:
                QMessageBox.critical(dialog, "Ошибка", "Цена и количество не могут быть отрицательными")
                return
            if not inputs["article"].text() or not inputs["name"].text():
                QMessageBox.critical(dialog, "Ошибка", "Заполните артикул и наименование")
                return

            values = (
                inputs["article"].text(),
                inputs["name"].text(),
                inputs["description"].text(),
                price,
                discount,
                quantity,
                inputs["unit"].text(),
                inputs["photo"].text(),
                lookups["category"][inputs["category"].currentText()],
                lookups["manufacturer"][inputs["manufacturer"].currentText()],
                lookups["supplier"][inputs["supplier"].currentText()],
            )

            if product_id:
                sql = """
                    UPDATE product
                    SET article=%s, name=%s, description=%s, price=%s, discount=%s,
                        quantity=%s, unit=%s, photo=%s,
                        category_id=%s, manufacturer_id=%s, supplier_id=%s
                    WHERE id=%s
                """
                db.execute(sql, values + (product_id,))
            else:
                sql = """
                    INSERT INTO product
                        (article, name, description, price, discount, quantity, unit, photo,
                         category_id, manufacturer_id, supplier_id)
                    VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s)
                """
                db.execute(sql, values)

            dialog.accept()
            load_products()

        save_button = QPushButton("Сохранить")
        save_button.clicked.connect(save)
        form.addRow(save_button)

        dialog.exec()      # модальное окно: второе окно редактирования открыть нельзя

    # удалить выбранный товар
    def delete_product():
        if not win.selected_id:
            QMessageBox.information(win, "Удаление", "Сначала выберите товар (клик по карточке)")
            return
        in_order = db.query("SELECT 1 FROM order_item WHERE product_id = %s", (win.selected_id,))
        if in_order:
            QMessageBox.warning(win, "Нельзя", "Товар есть в заказе — удалить нельзя")
            return
        answer = QMessageBox.question(win, "Удаление", "Удалить выбранный товар?")
        if answer == QMessageBox.StandardButton.Yes:
            db.execute("DELETE FROM product WHERE id = %s", (win.selected_id,))
            win.selected_id = None
            load_products()

    buttons = QHBoxLayout()
    main_layout.addLayout(buttons)

    add_button = QPushButton("Добавить товар")
    add_button.clicked.connect(lambda: open_form(None))
    buttons.addWidget(add_button)

    def edit_selected():
        if win.selected_id:
            open_form(win.selected_id)

    edit_button = QPushButton("Изменить")
    edit_button.clicked.connect(edit_selected)
    buttons.addWidget(edit_button)

    delete_button = QPushButton("Удалить")
    delete_button.clicked.connect(delete_product)
    buttons.addWidget(delete_button)

    buttons.addStretch()
    # ====== КОНЕЦ БЛОКА ======

    return win