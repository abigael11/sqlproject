# sqlproject
import mysql.connector
from tkinter import *
from tkinter import messagebox
from datetime import datetime

# ------------------ DATABASE CONNECTION ------------------
try:
    connection = mysql.connector.connect(
        host="localhost",
        user="root",
        password="Tanu@1234", # change this to your MySQL password
        database="restaurant_db"
    )
    cursor = connection.cursor()
except mysql.connector.Error as err:
    print("Connection Error:", err)
    exit()

# ------------------ USER REGISTRATION ------------------
def register_user():
    name = entry_name.get()
    email = entry_email.get()
    password = entry_password.get()
    role = role_var.get()

    if not name or not email or not password or not role:
        messagebox.showerror("Error", "All fields are required")
        return

    try:
        cursor.execute(
            "INSERT INTO users (name, email, password, role) VALUES (%s,%s,%s,%s)",
            (name, email, password, role)
        )
        connection.commit()

        # ADD THIS
        if role == "customer":
            cursor.execute(
                "INSERT INTO customer (name, email ) VALUES (%s,%s)",
                (name, email )
            )
            connection.commit()

        messagebox.showinfo("Success", f"{role.capitalize()} registered successfully!")
    except mysql.connector.IntegrityError:
        messagebox.showerror("Error", "Email already exists")

# ------------------ USER LOGIN ------------------
def login_user():
    email = entry_email.get()
    password = entry_password.get()
    role = role_var.get()

    cursor.execute(
        "SELECT * FROM users WHERE email=%s AND password=%s AND role=%s",
        (email, password, role)
    )
    user = cursor.fetchone()

    if user:
        messagebox.showinfo("Success", f"{role.capitalize()} login successful!")
        if role == 'admin':
            open_admin_window()
        else:
            open_customer_window(user[0])
    else:
        messagebox.showerror("Error", "Invalid credentials")

# ------------------ ADMIN PANEL ------------------
def open_admin_window():
    admin_win = Toplevel(root)
    admin_win.title("Admin Panel - Restaurant")
    admin_win.geometry("400x400")
    admin_win.config(bg="#d9f2ff")

    Label(admin_win, text="Admin Dashboard", font=("Arial", 18, "bold"), bg="#d9f2ff").pack(pady=10)

    Button(admin_win, text="Add Dish", command=add_dish, width=25, bg="#0096FF", fg="white").pack(pady=5)
    Button(admin_win, text="View Menu", command=view_menu, width=25, bg="#0096FF", fg="white").pack(pady=5)
    Button(admin_win, text="View Orders", command=view_orders, width=25, bg="#0096FF", fg="white").pack(pady=5)
    Button(admin_win, text="View Customers", command=view_customers, width=25, bg="#0096FF", fg="white").pack(pady=5)

def add_dish():
    name = simple_input("Enter Dish Name:")
    price = simple_input("Enter Price:")
    ingredients = simple_input("Enter Ingredient Units:")

    if not name or not price:
        return

    cursor.execute(
        "INSERT INTO dish (name, price, ingredient_units) VALUES (%s, %s, %s)",
        (name, price, ingredients)
    )
    connection.commit()
    messagebox.showinfo("Success", "Dish added successfully")

def view_menu():
    cursor.execute("SELECT dish_id, name, price, ingredient_units FROM dish")
    dishes = cursor.fetchall()
    menu_text = "\n".join([f"{d[0]} | {d[1]} | ₹{d[2]} | {d[3]}" for d in dishes]) or "No dishes found"
    messagebox.showinfo("Menu", menu_text)


def view_orders():
    cursor.execute("""
        SELECT o.order_id, u.name AS customer_name, d.name AS dish_name, 
               od.quantity, od.subtotal, o.delivery_status, o.order_time
        FROM orders o
        JOIN users u ON o.customer_id = u.user_id
        JOIN order_details od ON o.order_id = od.order_id
        JOIN dish d ON od.dish_id = d.dish_id
        ORDER BY o.order_id DESC
    """)
    orders = cursor.fetchall()

    if not orders:
        messagebox.showinfo("Orders", "No orders found.")
        return

    order_text = "\n".join([
        f"Order #{o[0]} | {o[1]} | {o[2]} | Qty:{o[3]} | ₹{o[4]} | {o[5]} | {o[6]}"
        for o in orders
    ])
    messagebox.showinfo("All Orders", order_text)


def view_customers():
    cursor.execute("SELECT user_id, name, email, role FROM users WHERE role='customer'")
    customers = cursor.fetchall()
    if not customers:
        messagebox.showinfo("Customers", "No customers found.")
        return

    cust_text = "\n".join([f"ID: {c[0]} | Name: {c[1]} | Email: {c[2]} | Role: {c[3]}" for c in customers])
    messagebox.showinfo("Customers", cust_text)


# ------------------ CUSTOMER PANEL ------------------
def open_customer_window(user_id):
    cust_win = Toplevel(root)
    cust_win.title("Customer Panel - Restaurant")
    cust_win.geometry("350x300")
    cust_win.config(bg="#ffeecb")

    Label(cust_win, text="Customer Dashboard", font=("Arial", 18, "bold"), bg="#ffeecb").pack(pady=10)

    Button(cust_win, text="View Menu", command=view_menu, width=20, bg="#ff9500", fg="white").pack(pady=5)
    Button(cust_win, text="Place Order", command=lambda: place_order(user_id), width=20, bg="#ff9500", fg="white").pack(pady=5)
    Button(cust_win, text="My Orders", command=lambda: view_my_orders(user_id), width=20, bg="#ff9500", fg="white").pack(pady=5)

def place_order(user_id):
    dish_id = simple_input("Enter Dish ID to Order:")
    quantity = simple_input("Enter Quantity:")

    if not dish_id or not quantity:
        return

    # Validate dish exists
    cursor.execute("SELECT price FROM dish WHERE dish_id=%s", (dish_id,))
    dish = cursor.fetchone()

    if not dish:
        messagebox.showerror("Error", "Invalid Dish ID")
        return

    price = float(dish[0])
    subtotal = price * int(quantity)

    try:
        # Create a new order (use default employee_id=1, branch_id=1)
        cursor.execute(
            "INSERT INTO orders (customer_id, employee_id, branch_id) VALUES (%s, 1, 1)",
            (user_id,)
        )
        connection.commit()

        # Get the newly created order_id
        cursor.execute("SELECT LAST_INSERT_ID()")
        order_id = cursor.fetchone()[0]

        # Add dish to order_details
        cursor.execute(
            "INSERT INTO order_details (order_id, dish_id, quantity, subtotal) VALUES (%s, %s, %s, %s)",
            (order_id, dish_id, quantity, subtotal)
        )
        connection.commit()

        messagebox.showinfo("Success", f"Order placed successfully! Total Amount: ₹{subtotal}")

    except mysql.connector.Error as err:
        messagebox.showerror("Database Error", f"Error: {err}")


def view_my_orders(user_id):
    cursor.execute("""
        SELECT o.order_id, d.name, od.quantity, od.subtotal, o.delivery_status
        FROM orders o
        JOIN order_details od ON o.order_id=od.order_id
        JOIN dish d ON od.dish_id=d.dish_id
        JOIN customer c ON o.customer_id=c.customer_id
        WHERE c.email IN (SELECT email FROM users WHERE user_id=%s)
    """, (user_id,))
    orders = cursor.fetchall()
    order_text = "\n".join([f"{o[0]} | {o[1]} | Qty:{o[2]} | ₹{o[3]} | {o[4]}" for o in orders]) or "No orders found"
    messagebox.showinfo("My Orders", order_text)

# ------------------ INPUT POPUP ------------------
def simple_input(prompt):
    input_win = Toplevel(root)
    input_win.title("Input")
    input_win.geometry("250x120")
    input_win.config(bg="white")

    Label(input_win, text=prompt, bg="white").pack(pady=5)
    e = Entry(input_win)
    e.pack(pady=5)

    result = []
    def submit():
        result.append(e.get())
        input_win.destroy()
    Button(input_win, text="Submit", command=submit, bg="#008000", fg="white").pack(pady=5)

    root.wait_window(input_win)
    return result[0] if result else None

# ------------------ MAIN WINDOW ------------------
root = Tk()
root.title("Restaurant Management System")
root.geometry("420x420")
root.config(bg="#f2f2f2")

Label(root, text="Restaurant Management System", font=("Arial", 20, "bold"), bg="#f2f2f2").pack(pady=15)

Label(root, text="Name", bg="#f2f2f2").pack()
entry_name = Entry(root)
entry_name.pack()

Label(root, text="Email", bg="#f2f2f2").pack()
entry_email = Entry(root)
entry_email.pack()

Label(root, text="Password", bg="#f2f2f2").pack()
entry_password = Entry(root, show="*")
entry_password.pack()

role_var = StringVar()
Radiobutton(root, text="Customer", variable=role_var, value="customer", bg="#f2f2f2").pack()
Radiobutton(root, text="Admin", variable=role_var, value="admin", bg="#f2f2f2").pack()

Button(root, text="Register", command=register_user, width=15, bg="#4CAF50", fg="white").pack(pady=5)
Button(root, text="Login", command=login_user, width=15, bg="#0078D7", fg="white").pack(pady=5)

root.mainloop()

if connection.is_connected():
    cursor.close()
    connection.close()
