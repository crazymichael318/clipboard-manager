# clipboard-manager
Simple clipboard manager

import tkinter as tk
import json
import pyperclip

FILE_NAME = "data.json"

def load_data():
    try:
        with open(FILE_NAME, "r", encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return []

def save_data():
    with open(FILE_NAME, "w", encoding="utf-8") as f:
        json.dump(items, f, ensure_ascii=False, indent=2)

def refresh_list():
    listbox.delete(0, tk.END)
    items.sort(key=lambda x: x["pinned"], reverse=True)
    for item in items:
        prefix = "📌 " if item["pinned"] else "    "
        clean_text = item["text"].replace("\n", " ")
        listbox.insert(tk.END, prefix + clean_text)

def toggle_pin():
    selected = listbox.curselection()
    if not selected:
        return
    index = selected[0]
    items[index]["pinned"] = not items[index]["pinned"]
    save_data()
    refresh_list()

def copy_selected():
    selected = listbox.curselection()
    if not selected:
        return
    index = selected[0]
    pyperclip.copy(items[index]["text"])

items = load_data()

root = tk.Tk()
root.title("Clipboard Manager")
root.geometry("400x500")

listbox = tk.Listbox(root, width=50, height=20)
listbox.pack(pady=10)

pin_btn = tk.Button(root, text="Pin / Unpin", command=toggle_pin)
pin_btn.pack(pady=5)

copy_btn = tk.Button(root, text="Copy Selected", command=copy_selected)
copy_btn.pack(pady=5)

refresh_list()
root.mainloop()
