from customtkinter import *
import threading
from socket import*



class MainWindow(CTk):
    def __init__(self):
        super().__init__()
        self.title("Чат")
        self.minsize(400 ,300)
        self.geometry("400x300")

        self.frame = CTkFrame(self, width = 0)
        self.frame.pack(side = "left", fill = "y")
        self.frame.pack_propagate(False)
        self.is_show_menu = False
        self.frame_width = 0
        self.menu_show_speed = 20

        self.label = CTkLabel(self.frame, text = "Ваше ім'я")
        self.label.pack(pady = 20)

        self.entry = CTkEntry(self.frame)
        self.entry(pady = 5)

        self.save_btn = CTkButton(self.frame, text = "Зберегти нік", command = self.save_username)
        self.save_btn.place(pady = 10)

        self.label_theme = CTkOptionMenu(self.frame, values = ["Темна", "Світла"], command = self.change_theme)

        self.theme = None

        self.chat_frame = CTkFrame(self)
        self.chat_frame.pack(side = "left", fill = "both", expand = True, padx = 5, pady = 5)

        self.btn = CTkButton(self, text = "=>", command = self.toggle_show_menu, width = 30)
        self.btn.place(x = 0, y = 0)

        self.chat_text = CTkTextbox(self, state = "disable")
        self.chat_text.pack(fill = "both", expand = True, padx = 5, pady = (5, 0))

        self.bottom_frame = CTkFrame(self.chat_frame)
        self.bottom_frame.pack(fill = "x", pady = 5)

        self.message_input = CTkEntry(self.bottom_frame, placeholder_text="Введіть повідомлення:")
        self.message_input.pack(side = "left", fill = "x", expand = True, padx = (0, 5))

        self.send_button = CTkButton(self, text = "=>", width = 40, height = 30)
        self.send_button.pack(side = "right")

        self.username = "user"

        try:
            self.sock = socket(AF_INET, SOCK_STREAM)
            self.sock.connect(())
            hello = f"TEXT@{self.username}@[SYSTEM] {self.username} приєднався до чату!\n"
            self.sock.send(hello.encode("utf-8"))
            threading.Thread(target = self.recv.message, daemon=True).start()
        except Exception as e:
            self.add_message(f"Не вдалось підключитися: {e}")

    def toggle_show_menu(self):
        if self.is_show_menu:
            self.is_show_menu = False
            self.close_menu()
        else:
            self.is_show_menu = True
            self.show_menu()

    def show_menu(self):
        if self.frame_width <= 200:
            self.frame_width += self.menu_show_speed
            self.frame.configure(width = self.frame_width, height = self.winfo_height())
            if self.frame_width >= 30:
                self.btn.configure(width = self.frame_width, text = "<=")
        if self.is_show_menu:
            self.after(20, self.show_menu)

    def close_menu(self):
        if self.frame_width >= 0:
            self.frame.width -= self.menu_show_speed
            self.frame.configure(width = self.frame_width, text = "=>")
        if not self.is_show_menu:
            self.after(20, self.close_menu)

    def change_theme(self, value):
        if value == "Темна":
            set_appearance_mode("dark")
        else:
            set_appearance_mode("light")

    def send_message(self):
        if value == 'Темна':
            message = self.message_input.get()
        if message:
            self.add_message("f{self.username}: {message}")
            data = f"TEXT{self.username}@{message}\n"
            try:
                self.sock.sandall(data.encode())
            except:
                pass
        self.message_input.event_delete(0,END)

    def add_message(self, text):
        self.chat_text.configure(state = 'normal')
        self.chat_text.insert(END, text + '\n')
        self.chat_text.configure(state = 'disabled')
        self.chat_text.see(END)

    def recv_message(self):
        buffer = ""
        while True:
            try:
                chunk = self.sock.recv(4096)
                if not chunk:
                    break
                buffer += chunk.decode()

                while "\n" in buffer:
                    line, buffer = buffer.split("\n", 1)
                    self.handle_line(line.strip())
            except:
                break
        self




    def save_username(self):
        new_name = self.entry.get().strip()
        if new_name:
            old_name = self.username
            self.username = new_name
            try:
                msg = f"TEXT{self.username}@[SYSTEM] {old_name} змінив своє ім'я на {self.username}\n"
                self.sock.send(msg.encode("utf-8"))
            except:
                pass
            self.add_messages(f"Нік змінено на {self.username}")
        else:
            self.add_messages("Ім'я не можу бути порожнім")


win = MainWindow()
win.mainloop()
