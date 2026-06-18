import tkinter as tk
from tkinter import messagebox

class Calculator:
    def __init__(self, root):
        self.root = root
        self.root.title("Simple Calculator")
        self.root.geometry("350x500")
        self.root.configure(bg="#202020")
        self.root.resizable(False, False)
        
        self.expression = ""
        
        # Display Screen
        self.display_var = tk.StringVar(value="0")
        self.create_display()
        
        # Buttons Layout
        self.create_buttons()

    def create_display(self):
        display_frame = tk.Frame(self.root, height=100, bg="#202020")
        display_frame.pack(expand=True, fill="both")
        
        display_label = tk.Label(
            display_frame, 
            textvariable=self.display_var, 
            anchor="e", 
            bg="#202020", 
            fg="#FFFFFF", 
            font=("Arial", 36, "bold"), 
            padx=24
        )
        display_label.pack(expand=True, fill="both")

    def create_buttons(self):
        button_frame = tk.Frame(self.root, bg="#202020")
        button_frame.pack(expand=True, fill="both")
        
        # Grid layout definition
        buttons = {
            'C': (1, 1), '/': (1, 2), '*': (1, 3), '⌫': (1, 4),
            '7': (2, 1), '8': (2, 2), '9': (2, 3), '-': (2, 4),
            '4': (3, 1), '5': (3, 2), '6': (3, 3), '+': (3, 4),
            '1': (4, 1), '2': (4, 2), '3': (4, 3), '=': (4, 4),
            '0': (5, 1), '.': (5, 3)
        }
        
        # Configure weights for uniform sizing
        for i in range(1, 6):
            button_frame.rowconfigure(i, weight=1)
            button_frame.columnconfigure(i, weight=1)
            
        for text, grid_pos in buttons.items():
            # Special spanning for specific buttons to balance layout
            row, col = grid_pos
            colspan = 2 if text == '0' else 1
            rowspan = 2 if text == '=' else 1
            
            # Styling colors
            if text in ['C', '⌫']:
                bg_color, fg_color = "#F05454", "#FFFFFF"
            elif text in ['/', '*', '-', '+', '=']:
                bg_color, fg_color = "#30475E", "#FFFFFF"
            else:
                bg_color, fg_color = "#3A3B3C", "#FFFFFF"
                
            btn = tk.Button(
                button_frame, 
                text=text, 
                bg=bg_color, 
                fg=fg_color, 
                font=("Arial", 18, "bold"),
                borderwidth=0, 
                relief="flat",
                command=lambda t=text: self.on_button_click(t)
            )
            btn.grid(row=row, column=col, columnspan=colspan, rowspan=rowspan, sticky="nsew", padx=2, pady=2)

    def on_button_click(self, char):
        if char == 'C':
            self.expression = ""
            self.display_var.set("0")
        elif char == '⌫':
            self.expression = self.expression[:-1]
            self.display_var.set(self.expression if self.expression else "0")
        elif char == '=':
            try:
                # Safely evaluate mathematical expressions
                result = str(eval(self.expression))
                # Format float results to prevent trailing zeros
                if '.' in result and result.split('.')[1] == '0':
                    result = result.split('.')[0]
                self.display_var.set(result)
                self.expression = result
            except ZeroDivisionError:
                messagebox.showerror("Error", "Cannot divide by zero")
                self.clear_screen()
            except Exception:
                messagebox.showerror("Error", "Invalid Expression")
                self.clear_screen()
        else:
            # Handle starting clean if screen currently shows 0
            if self.display_var.get() == "0" and char not in ['/', '*', '-', '+', '.']:
                self.expression = ""
            
            self.expression += str(char)
            self.display_var.set(self.expression)

    def clear_screen(self):
        self.expression = ""
        self.display_var.set("0")

if __name__ == "__main__":
    root = tk.Tk()
    app = Calculator(root)
    root.mainloop()
