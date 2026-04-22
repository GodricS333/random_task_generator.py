import tkinter as tk
from tkinter import ttk, messagebox
import random
import json
import os
from datetime import datetime

# Предопределённые задачи
DEFAULT_TASKS = [
    {"name": "Прочитать статью", "type": "учёба"},
    {"name": "Сделать зарядку", "type": "спорт"},
    {"name": "Написать отчёт", "type": "работа"},
    {"name": "Изучить новый Python модуль", "type": "учёба"},
    {"name": "Пробежка 5 км", "type": "спорт"},
    {"name": "Позвонить клиенту", "type": "работа"}
]

HISTORY_FILE = "task_history.json"

class RandomTaskGenerator:
    def __init__(self, root):
        self.root = root
        self.root.title("Random Task Generator")
        self.root.geometry("600x500")
        
        self.tasks = []          # Список всех задач
        self.history = []        # История сгенерированных задач
        
        self.load_data()
        
        # Создание интерфейса
        self.create_widgets()
        self.update_task_list()
        self.update_history_display()
    
    def create_widgets(self):
        # Рамка для генерации задачи
        frame_gen = ttk.LabelFrame(self.root, text="Генератор задач", padding=10)
        frame_gen.pack(fill="x", padx=10, pady=5)
        
        self.generate_btn = ttk.Button(frame_gen, text="Сгенерировать задачу", command=self.generate_task)
        self.generate_btn.pack(pady=5)
        
        self.current_task_label = ttk.Label(frame_gen, text="Нажмите кнопку для генерации", font=("Arial", 12))
        self.current_task_label.pack(pady=5)
        
        # Рамка для фильтрации
        frame_filter = ttk.LabelFrame(self.root, text="Фильтрация", padding=10)
        frame_filter.pack(fill="x", padx=10, pady=5)
        
        ttk.Label(frame_filter, text="Тип задачи:").pack(side="left", padx=5)
        self.filter_var = tk.StringVar(value="все")
        filter_combo = ttk.Combobox(frame_filter, textvariable=self.filter_var, 
                                    values=["все", "учёба", "спорт", "работа"], state="readonly")
        filter_combo.pack(side="left", padx=5)
        filter_combo.bind("<<ComboboxSelected>>", lambda e: self.update_task_list())
        
        # Рамка со списком доступных задач
        frame_tasks = ttk.LabelFrame(self.root, text="Доступные задачи", padding=10)
        frame_tasks.pack(fill="both", expand=True, padx=10, pady=5)
        
        # Список задач
        self.tasks_listbox = tk.Listbox(frame_tasks, height=6)
        self.tasks_listbox.pack(fill="both", expand=True)
        
        # Добавление новой задачи
        frame_add = ttk.Frame(frame_tasks)
        frame_add.pack(fill="x", pady=5)
        
        ttk.Label(frame_add, text="Новая задача:").pack(side="left", padx=5)
        self.new_task_entry = ttk.Entry(frame_add)
        self.new_task_entry.pack(side="left", fill="x", expand=True, padx=5)
        
        ttk.Label(frame_add, text="Тип:").pack(side="left", padx=5)
        self.new_task_type = ttk.Combobox(frame_add, values=["учёба", "спорт", "работа"], width=10)
        self.new_task_type.pack(side="left", padx=5)
        self.new_task_type.set("учёба")
        
        ttk.Button(frame_add, text="Добавить", command=self.add_task).pack(side="left", padx=5)
        ttk.Button(frame_add, text="Удалить выбранную", command=self.delete_task).pack(side="left", padx=5)
        
        # Рамка для истории
        frame_history = ttk.LabelFrame(self.root, text="История задач", padding=10)
        frame_history.pack(fill="both", expand=True, padx=10, pady=5)
        
        self.history_listbox = tk.Listbox(frame_history)
        self.history_listbox.pack(fill="both", expand=True)
        
        # Кнопки управления историей
        frame_history_btns = ttk.Frame(frame_history)
        frame_history_btns.pack(fill="x", pady=5)
        ttk.Button(frame_history_btns, text="Очистить историю", command=self.clear_history).pack(side="left", padx=5)
        ttk.Button(frame_history_btns, text="Сохранить историю", command=self.save_history).pack(side="left", padx=5)
    
    def load_data(self):
        # Загрузка задач из файла или использование предопределённых
        tasks_file = "tasks.json"
        if os.path.exists(tasks_file):
            try:
                with open(tasks_file, "r", encoding="utf-8") as f:
                    self.tasks = json.load(f)
            except:
                self.tasks = DEFAULT_TASKS.copy()
        else:
            self.tasks = DEFAULT_TASKS.copy()
        
        # Загрузка истории
        if os.path.exists(HISTORY_FILE):
            try:
                with open(HISTORY_FILE, "r", encoding="utf-8") as f:
                    self.history = json.load(f)
            except:
                self.history = []
    
    def save_tasks(self):
        with open("tasks.json", "w", encoding="utf-8") as f:
            json.dump(self.tasks, f, ensure_ascii=False, indent=2)
    
    def save_history(self):
        with open(HISTORY_FILE, "w", encoding="utf-8") as f:
            json.dump(self.history, f, ensure_ascii=False, indent=2)
        messagebox.showinfo("Сохранение", "История сохранена в файл")
    
    def update_task_list(self):
        self.tasks_listbox.delete(0, tk.END)
        filter_type = self.filter_var.get()
        
        for task in self.tasks:
            if filter_type == "все" or task["type"] == filter_type:
                display_text = f"{task['name']} [{task['type']}]"
                self.tasks_listbox.insert(tk.END, display_text)
    
    def update_history_display(self):
        self.history_listbox.delete(0, tk.END)
        for item in reversed(self.history):  # Показываем последние сверху
            self.history_listbox.insert(tk.END, item)
    
    def generate_task(self):
        if not self.tasks:
            messagebox.showwarning("Нет задач", "Список задач пуст. Добавьте задачи!")
            return
        
        task = random.choice(self.tasks)
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        history_entry = f"[{timestamp}] {task['name']} ({task['type']})"
        
        self.history.append(history_entry)
        self.current_task_label.config(text=f"Текущая задача: {task['name']} [{task['type']}]")
        self.update_history_display()
        self.save_history()
    
    def add_task(self):
        task_name = self.new_task_entry.get().strip()
        task_type = self.new_task_type.get()
        
        # Проверка на пустую строку
        if not task_name:
            messagebox.showwarning("Ошибка", "Название задачи не может быть пустым!")
            return
        
        # Проверка на дубликат
        for task in self.tasks:
            if task["name"].lower() == task_name.lower():
                messagebox.showwarning("Ошибка", "Такая задача уже существует!")
                return
        
        self.tasks.append({"name": task_name, "type": task_type})
        self.save_tasks()
        self.update_task_list()
        self.new_task_entry.delete(0, tk.END)
        messagebox.showinfo("Успех", f"Задача '{task_name}' добавлена!")
    
    def delete_task(self):
        selection = self.tasks_listbox.curselection()
        if not selection:
            messagebox.showwarning("Ошибка", "Выберите задачу для удаления!")
            return
        
        # Получаем текст выбранной задачи и извлекаем название
        selected_text = self.tasks_listbox.get(selection[0])
        task_name = selected_text.split(" [")[0]
        
        # Удаляем задачу
        for i, task in enumerate(self.tasks):
            if task["name"] == task_name:
                del self.tasks[i]
                break
        
        self.save_tasks()
        self.update_task_list()
        messagebox.showinfo("Успех", f"Задача '{task_name}' удалена!")
    
    def clear_history(self):
        if messagebox.askyesno("Подтверждение", "Очистить всю историю?"):
            self.history = []
            self.update_history_display()
            self.save_history()

if __name__ == "__main__":
    root = tk.Tk()
    app = RandomTaskGenerator(root)
    root.mainloop()
