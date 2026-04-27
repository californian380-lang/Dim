import tkinter as tk
from tkinter import ttk, messagebox, filedialog
from datetime import datetime
import json
import os

class ExpenseTrackerApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Трекер расходов")
        self.root.geometry("800x600") # Установим размер окна по умолчанию
        self.root.resizable(False, False)

        self.expenses = [] # Список для хранения всех расходов
        self.current_file = None # Для отслеживания текущего открытого файла

        self._create_widgets()
        self._load_expenses_from_default() # Попытка загрузить расходы при запуске

    def _create_widgets(self):
        # --- Фрейм для ввода данных ---
        input_frame = ttk.LabelFrame(self.root, text="Добавить новый расход")
        input_frame.pack(padx=10, pady=10, fill="x")

        # Сумма
        ttk.Label(input_frame, text="Сумма:").grid(row=0, column=0, padx=5, pady=5, sticky="w")
        self.amount_entry = ttk.Entry(input_frame, width=20)
        self.amount_entry.grid(row=0, column=1, padx=5, pady=5, sticky="ew")

        # Категория
        ttk.Label(input_frame, text="Категория:").grid(row=1, column=0, padx=5, pady=5, sticky="w")
        self.categories = ["Еда", "Транспорт", "Развлечения", "Одежда", "Коммунальные услуги", "Другое"]
        self.category_combobox = ttk.Combobox(input_frame, values=self.categories, width=18)
        self.category_combobox.grid(row=1, column=1, padx=5, pady=5, sticky="ew")
        self.category_combobox.set(self.categories[0]) # Установить значение по умолчанию

        # Дата
        ttk.Label(input_frame, text="Дата (ГГГГ-ММ-ДД):").grid(row=2, column=0, padx=5, pady=5, sticky="w")
        self.date_entry = ttk.Entry(input_frame, width=20)
        self.date_entry.grid(row=2, column=1, padx=5, pady=5, sticky="ew")
        self.date_entry.insert(0, datetime.now().strftime("%Y-%m-%d")) # Дата по умолчанию

        # Кнопка добавления расхода
        add_button = ttk.Button(input_frame, text="Добавить расход", command=self._add_expense)
        add_button.grid(row=3, column=0, columnspan=2, pady=10)

        # --- Фрейм для фильтрации и суммы ---
        filter_sum_frame = ttk.LabelFrame(self.root, text="Фильтрация и подсчёт суммы")
        filter_sum_frame.pack(padx=10, pady=10, fill="x")

        # Фильтр по категории
        ttk.Label(filter_sum_frame, text="Фильтр по категории:").grid(row=0, column=0, padx=5, pady=5, sticky="w")
        filter_categories = ["Все категории"] + self.categories
        self.filter_category_combobox = ttk.Combobox(filter_sum_frame, values=filter_categories, width=18)
        self.filter_category_combobox.grid(row=0, column=1, padx=5, pady=5, sticky="ew")
        self.filter_category_combobox.set("Все категории")
        self.filter_category_combobox.bind("<<ComboboxSelected>>", self._apply_filters)

        # Фильтр по дате
        ttk.Label(filter_sum_frame, text="Начальная дата (ГГГГ-ММ-ДД):").grid(row=1, column=0, padx=5, pady=5, sticky="w")
        self.filter_start_date_entry = ttk.Entry(filter_sum_frame, width=20)
        self.filter_start_date_entry.grid(row=1, column=1, padx=5, pady=5, sticky="ew")

        ttk.Label(filter_sum_frame, text="Конечная дата (ГГГГ-ММ-ДД):").grid(row=2, column=0, padx=5, pady=5, sticky="w")
        self.filter_end_date_entry = ttk.Entry(filter_sum_frame, width=20)
        self.filter_end_date_entry.grid(row=2, column=1, padx=5, pady=5, sticky="ew")

        filter_button = ttk.Button(filter_sum_frame, text="Применить фильтр", command=self._apply_filters)
        filter_button.grid(row=3, column=0, columnspan=2, pady=10)

        # Сумма расходов за период
        self.total_sum_label = ttk.Label(filter_sum_frame, text="Общая сумма расходов (с учетом фильтров): 0.00")
        self.total_sum_label.grid(row=4, column=0, columnspan=2, pady=5)

        # --- Таблица расходов ---
        self.tree = ttk.Treeview(self.root, columns=("amount", "category", "date"), show="headings")
        self.tree.heading("amount", text="Сумма")
        self.tree.heading("category", text="Категория")
        self.tree.heading("date", text="Дата")
        self.tree.column("amount", width=100, anchor="center")
        self.tree.column("category", width=150, anchor="center")
        self.tree.column("date", width=100, anchor="center")
        self.tree.pack(padx=10, pady=10, fill="both", expand=True)

        # Контекстное меню для таблицы
        self.tree.bind("<Button-3>", self._show_context_menu)
        
        # --- Меню приложения ---
        menubar = tk.Menu(self.root)
        self.root.config(menu=menubar)

        file_menu = tk.Menu(menubar, tearoff=0)
        menubar.add_cascade(label="Файл", menu=file_menu)
        file_menu.add_command(label="Новый", command=self._new_file)
        file_menu.add_command(label="Открыть...", command=self._load_expenses_dialog)
        file_menu.add_command(label="Сохранить", command=self._save_expenses)
        file_menu.add_command(label="Сохранить как...", command=self._save_expenses_as)
        file_menu.add_separator()
        file_menu.add_command(label="Выход", command=self.root.quit)

        self._update_expense_list(self.expenses)

    def _add_expense(self):
        amount_str = self.amount_entry.get()
        category = self.category_combobox.get()
        date_str = self.date_entry.get()

        # Валидация суммы
        try:
            amount = float(amount_str)
            if amount <= 0:
                messagebox.showerror("Ошибка ввода", "Сумма должна быть положительным числом.")
                return
        except ValueError:
            messagebox.showerror("Ошибка ввода", "Сумма должна быть числом.")
            return

        # Валидация даты
        try:
            datetime.strptime(date_str, "%Y-%m-%d")
        except ValueError:
            messagebox.showerror("Ошибка ввода", "Дата должна быть в формате ГГГГ-ММ-ДД.")
            return

        expense = {"amount": amount, "category": category, "date": date_str}
        self.expenses.append(expense)
        self.expenses.sort(key=lambda x: datetime.strptime(x["date"], "%Y-%m-%d")) # Сортировка по дате
        
        self._apply_filters() # Применить фильтры и обновить отображение
        
        # Очистка полей ввода
        self.amount_entry.delete(0, tk.END)
        # self.category_combobox.set(self.categories[0]) # Можно оставить текущую категорию
        self.date_entry.delete(0, tk.END)
        self.date_entry.insert(0, datetime.now().strftime("%Y-%m-%d"))

    def _update_expense_list(self, expenses_to_display):
        # Очистка таблицы
        for item in self.tree.get_children():
            self.tree.delete(item)
        
        # Добавление отфильтрованных расходов
        for exp in expenses_to_display:
            self.tree.insert("", "end", values=(f"{exp['amount']:.2f}", exp["category"], exp["date"]))
        
        self._calculate_total_sum(expenses_to_display)

    def _apply_filters(self, event=None):
        filtered_expenses = []
        
        # Получение критериев фильтрации
        filter_category = self.filter_category_combobox.get()
        filter_start_date_str = self.filter_start_date_entry.get()
        filter_end_date_str = self.filter_end_date_entry.get()

        filter_start_date = None
        filter_end_date = None

        # Валидация дат фильтра
        if filter_start_date_str:
            try:
                filter_start_date = datetime.strptime(filter_start_date_str, "%Y-%m-%d")
            except ValueError:
                messagebox.showerror("Ошибка фильтрации", "Начальная дата должна быть в формате ГГГГ-ММ-ДД.")
                return
        
        if filter_end_date_str:
            try:
                filter_end_date = datetime.strptime(filter_end_date_str, "%Y-%m-%d")
            except ValueError:
                messagebox.showerror("Ошибка фильтрации", "Конечная дата должна быть в формате ГГГГ-ММ-ДД.")
                return

        for exp in self.expenses:
            match_category = (filter_category == "Все категории" or exp["category"] == filter_category)
            
            exp_date = datetime.strptime(exp["date"], "%Y-%m-%d")
            match_date = True
            if filter_start_date and exp_date < filter_start_date:
                match_date = False
            if filter_end_date and exp_date > filter_end_date:
                match_date = False
            
            if match_category and match_date:
                filtered_expenses.append(exp)
        
        self._update_expense_list(filtered_expenses)

    def _calculate_total_sum(self, expenses_list):
        total_sum = sum(exp["amount"] for exp in expenses_list)
        self.total_sum_label.config(text=f"Общая сумма расходов (с учетом фильтров): {total_sum:.2f}")

    def _new_file(self):
        if messagebox.askyesno("Новый файл", "Вы хотите сохранить текущие расходы перед созданием нового файла?"):
            self._save_expenses()
        self.expenses = []
        self.current_file = None
        self._update_expense_list(self.expenses)
        self.root.title("Трекер расходов")

    def _load_expenses_dialog(self):
        filepath = filedialog.askopenfilename(
            defaultextension=".json",
            filetypes=[("JSON files", "*.json"), ("All Files", "*.*")]
        )
        if filepath:
            self._load_expenses_from_file(filepath)

    def _load_expenses_from_file(self, filepath):
        try:
            with open(filepath, "r", encoding="utf-8") as f:
                self.expenses = json.load(f)
            self.current_file = filepath
            self.root.title(f"Трекер расходов - {os.path.basename(filepath)}")
            self.expenses.sort(key=lambda x: datetime.strptime(x["date"], "%Y-%m-%d"))
            self._apply_filters()
            messagebox.showinfo("Загрузка", "Расходы успешно загружены.")
        except FileNotFoundError:
            messagebox.showerror("Ошибка", "Файл не найден.")
        except json.JSONDecodeError:
            messagebox.showerror("Ошибка", "Некорректный формат JSON файла.")
        except Exception as e:
            messagebox.showerror("Ошибка", f"Произошла ошибка при загрузке: {e}")

    def _load_expenses_from_default(self):
        # Загружаем из default.json если он существует
        default_file = "default_expenses.json"
        if os.path.exists(default_file):
            self._load_expenses_from_file(default_file)
            self.current_file = None # Не привязываем к default, чтобы не перезаписывать без спроса

    def _save_expenses(self):
        if self.current_file:
            self._save_expenses_to_file(self.current_file)
        else:
            self._save_expenses_as()

    def _save_expenses_as(self):
        filepath = filedialog.asksaveasfilename(
            defaultextension=".json",
            filetypes=[("JSON files", "*.json"), ("All Files", "*.*")]
        )
        if filepath:
            self._save_expenses_to_file(filepath)
            self.current_file = filepath
            self.root.title(f"Трекер расходов - {os.path.basename(filepath)}")

    def _save_expenses_to_file(self, filepath):
        try:
            with open(filepath, "w", encoding="utf-8") as f:
                json.dump(self.expenses, f, ensure_ascii=False, indent=4)
            messagebox.showinfo("Сохранение", "Расходы успешно сохранены.")
        except Exception as e:
            messagebox.showerror("Ошибка", f"Произошла ошибка при сохранении: {e}")

    def _show_context_menu(self, event):
        item_id = self.tree.identify_row(event.y)
        if item_id:
            self.tree.selection_set(item_id) # Выбираем элемент
            context_menu = tk.Menu(self.root, tearoff=0)
            context_menu.add_command(label="Удалить расход", command=self._delete_selected_expense)
            context_menu.post(event.x_root, event.y_root)

    def _delete_selected_expense(self):
        selected_item = self.tree.selection()
        if not selected_item:
            messagebox.showwarning("Удаление расхода", "Выберите расход для удаления.")
            return

        confirm = messagebox.askyesno("Подтверждение", "Вы уверены, что хотите удалить выбранный расход?")
        if confirm:
            # Получаем данные выбранного расхода из Treeview
            values = self.tree.item(selected_item[0], 'values')
            amount = float(values[0])
            category = values[1]
            date = values[2]

            # Находим и удаляем расход из основного списка XXXINLINECODEXXX1XXXINLINECODEXXX
            # Ищем первое совпадение, чтобы избежать ошибок при дубликатах
            for i, exp in enumerate(self.expenses):
                if exp["amount"] == amount and exp["category"] == category and exp["date"] == date:
                    del self.expenses[i]
                    break
            
            self._apply_filters() # Обновить отображение после удаления

if __name__ == "__main__":
    root = tk.Tk()
    app = ExpenseTrackerApp(root)
    root.mainloop()# Dim
?
