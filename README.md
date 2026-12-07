# CAL



import tkinter as tk
from tkinter import ttk, messagebox
import sqlite3
from datetime import date, timedelta

DB = "tooltrack.db"


class ToolTrack:
    def __init__(self, root):
        self.root = root
        self.root.title("ToolTrack | Tool Management System")
        self.root.geometry("1150x720")
        self.root.minsize(950, 600)

        self.db = sqlite3.connect(DB)
        self.db.execute("""
            CREATE TABLE IF NOT EXISTS tools (
                sl TEXT PRIMARY KEY,
                name TEXT,
                serial TEXT,
                home TEXT,
                location TEXT,
                building TEXT,
                borrower TEXT,
                due TEXT,
                status TEXT
            )
        """)
        self.db.execute("""
            CREATE TABLE IF NOT EXISTS history (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                sl TEXT,
                action TEXT,
                from_location TEXT,
                to_location TEXT,
                employee TEXT,
                event_date TEXT
            )
        """)
        self.db.commit()

        self.seed_demo_data()
        self.build_ui()
        self.refresh()

    def seed_demo_data(self):
        count = self.db.execute(
            "SELECT COUNT(*) FROM tools"
        ).fetchone()[0]

        if count == 0:
            today = date.today()
            samples = [
                ("SL-1001", "Digital Caliper", "DC-441",
                 "R1-B01-S01", "R1-B01-S01", "Building 1",
                 "", (today + timedelta(days=15)).isoformat(), "Available"),
                ("SL-1002", "Torque Wrench", "TW-208",
                 "R1-B01-S02", "R1-B01-S02", "Building 1",
                 "", (today + timedelta(days=60)).isoformat(), "Available"),
                ("SL-1003", "Pressure Gauge", "PG-901",
                 "R2-B02-S01", "Inspection Lab", "Building 2",
                 "John Smith", (today - timedelta(days=5)).isoformat(),
                 "Loaned"),
                ("SL-1004", "Micrometer", "MC-120",
                 "R1-B02-S01", "Calibration Room", "Building 1",
                 "", (today + timedelta(days=3)).isoformat(),
                 "At Calibration"),
                ("SL-1005", "Height Gauge", "HG-335",
                 "R2-B01-S03", "R2-B01-S03", "Building 2",
                 "", (today + timedelta(days=120)).isoformat(),
                 "Available"),
            ]
            self.db.executemany(
                "INSERT INTO tools VALUES (?,?,?,?,?,?,?,?,?)",
                samples
            )
            self.db.commit()

    def build_ui(self):
        style = ttk.Style()
        style.theme_use("clam")

        style.configure("Treeview", rowheight=30, font=("Segoe UI", 10))
        style.configure("Treeview.Heading",
                        font=("Segoe UI", 10, "bold"))
        style.configure("TButton", font=("Segoe UI", 10), padding=7)

        header = tk.Frame(self.root, bg="#17283f", height=75)
        header.pack(fill="x")
        header.pack_propagate(False)

        tk.Label(header, text="TOOLTRACK",
                 bg="#17283f", fg="white",
                 font=("Segoe UI", 21, "bold")).pack(
                     side="left", padx=25, pady=15)
        tk.Label(header, text="TOOL & CALIBRATION MANAGEMENT",
                 bg="#17283f", fg="#b8c8dc",
                 font=("Segoe UI", 10)).pack(
                     side="left", pady=22)

        self.tabs = ttk.Notebook(self.root)
        self.tabs.pack(fill="both", expand=True, padx=15, pady=12)

        self.inventory_tab = ttk.Frame(self.tabs, padding=12)
        self.checkout_tab = ttk.Frame(self.tabs, padding=12)
        self.history_tab = ttk.Frame(self.tabs, padding=12)

        self.tabs.add(self.inventory_tab, text="  Inventory  ")
        self.tabs.add(self.checkout_tab, text="  Checkout / Return  ")
        self.tabs.add(self.history_tab, text="  Movement History  ")

        self.build_inventory()
        self.build_checkout()
        self.build_history()

        footer = tk.Label(
            self.root,
            text="TOOLTRACK DEMO  |  Local database  |  Sample records included",
            bg="#edf1f5", fg="#526174",
            anchor="w", padx=15, pady=7
        )
        footer.pack(fill="x")

    def build_inventory(self):
        top = ttk.Frame(self.inventory_tab)
        top.pack(fill="x")

        self.summary = ttk.Label(
            top, text="", font=("Segoe UI", 11, "bold"))
        self.summary.pack(side="left", pady=8)

        ttk.Button(top, text="+ Add Tool",
                   command=self.add_tool).pack(side="right", padx=4)
        ttk.Button(top, text="Edit Selected",
                   command=self.edit_tool).pack(side="right", padx=4)
        ttk.Button(top, text="Refresh",
                   command=self.refresh).pack(side="right", padx=4)

        search_frame = ttk.Frame(self.inventory_tab)
        search_frame.pack(fill="x", pady=10)

        ttk.Label(search_frame, text="Search tools:").pack(side="left")
        self.search_var = tk.StringVar()
        search = ttk.Entry(search_frame, textvariable=self.search_var,
                           width=35)
        search.pack(side="left", padx=8)
        search.bind("<KeyRelease>", lambda e: self.refresh())

        ttk.Label(search_frame, text="Scan SL barcode:").pack(
            side="left", padx=(20, 5))
        self.scan_var = tk.StringVar()
        scan = ttk.Entry(search_frame, textvariable=self.scan_var, width=22)
        scan.pack(side="left")
        scan.bind("<Return>", self.scan_tool)

        columns = ("sl", "name", "location", "building",
                   "borrower", "due", "status")
        self.tree = ttk.Treeview(
            self.inventory_tab, columns=columns,
            show="headings", selectmode="browse"
        )

        headings = {
            "sl": "SL NUMBER",
            "name": "TOOL DESCRIPTION",
            "location": "CURRENT LOCATION",
            "building": "BUILDING",
            "borrower": "CUSTODIAN",
            "due": "CALIBRATION DUE",
            "status": "STATUS"
        }
        widths = {
            "sl": 110, "name": 180, "location": 160,
            "building": 120, "borrower": 130,
            "due": 130, "status": 120
        }

        for col in columns:
            self.tree.heading(col, text=headings[col])
            self.tree.column(col, width=widths[col], anchor="w")

        self.tree.pack(fill="both", expand=True)

        self.tree.tag_configure("overdue", foreground="#c0392b")
        self.tree.tag_configure("soon", foreground="#b9770e")

        buttons = ttk.Frame(self.inventory_tab)
        buttons.pack(fill="x", pady=10)

        ttk.Button(buttons, text="Delete Tool",
                   command=self.delete_tool).pack(side="left", padx=4)
        ttk.Button(buttons, text="Calibration Dashboard",
                   command=self.calibration_report).pack(side="left", padx=4)
        ttk.Button(buttons, text="Print Tool Record",
                   command=self.print_record).pack(side="left", padx=4)

    def build_checkout(self):
        ttk.Label(
            self.checkout_tab, text="Tool Checkout & Movement",
            font=("Segoe UI", 17, "bold")
        ).pack(anchor="w", pady=(5, 15))

        form = ttk.Frame(self.checkout_tab)
        form.pack(anchor="w", fill="x")

        self.fields = {}
        labels = [
            ("SL Number", "sl"),
            ("Employee / Custodian", "employee"),
            ("Destination Building", "building"),
            ("Destination Location", "location"),
        ]

        for i, (label, key) in enumerate(labels):
            ttk.Label(form, text=label).grid(
                row=i, column=0, sticky="w", pady=9)
            entry = ttk.Entry(form, width=40)
            entry.grid(row=i, column=1, sticky="w", padx=15, pady=9)
            self.fields[key] = entry

        ttk.Label(form, text="Action").grid(
            row=4, column=0, sticky="w", pady=9)
        self.action = tk.StringVar(value="Checkout / Move")
        ttk.Combobox(
            form, textvariable=self.action,
            values=["Checkout / Move", "Return to Home Location",
                    "Send to Calibration"],
            state="readonly", width=37
        ).grid(row=4, column=1, sticky="w", padx=15, pady=9)

        ttk.Button(
            form, text="Record Movement",
            command=self.record_movement
        ).grid(row=5, column=1, sticky="w", padx=15, pady=20)

        ttk.Label(
            self.checkout_tab,
            text="Tip: A USB barcode scanner that types like a keyboard "
                 "can scan directly into the SL Number field.",
            foreground="#526174", wraplength=700
        ).pack(anchor="w", pady=20)

    def build_history(self):
        ttk.Label(
            self.history_tab, text="Movement History",
            font=("Segoe UI", 17, "bold")
        ).pack(anchor="w", pady=(5, 15))

        columns = ("date", "sl", "action", "from", "to", "employee")
        self.history_tree = ttk.Treeview(
            self.history_tab, columns=columns, show="headings"
        )

        headings = {
            "date": "DATE / TIME",
            "sl": "SL NUMBER",
            "action": "ACTION",
            "from": "FROM",
            "to": "TO",
            "employee": "EMPLOYEE"
        }

        for col in columns:
            self.history_tree.heading(col, text=headings[col])
            self.history_tree.column(col, width=155)

        self.history_tree.pack(fill="both", expand=True)

    def refresh(self):
        if not hasattr(self, "tree"):
            return

        for item in self.tree.get_children():
            self.tree.delete(item)

        query = self.search_var.get().strip().lower()
        rows = self.db.execute(
            "SELECT * FROM tools ORDER BY sl"
        ).fetchall()

        total = len(rows)
        overdue = 0
        soon = 0

        for row in rows:
            sl, name, serial, home, location, building, borrower, due, status = row

            if query and not any(
                query in str(value).lower() for value in row
            ):
                continue

            try:
                days = (date.fromisoformat(due) - date.today()).days
            except Exception:
                days = 99999

            tag = ""
            if days < 0:
                overdue += 1
                tag = "overdue"
            elif days <= 30:
                soon += 1
                tag = "soon"

            self.tree.insert(
                "", "end", iid=sl,
                values=(sl, name, location, building,
                        borrower, due, status),
                tags=(tag,) if tag else ()
            )

        self.summary.config(
            text=f"Total tools: {total}     "
                 f"Due within 30 days: {soon}     "
                 f"Overdue: {overdue}"
        )
        self.refresh_history()

    def refresh_history(self):
        for item in self.history_tree.get_children():
            self.history_tree.delete(item)

        rows = self.db.execute(
            "SELECT event_date, sl, action, from_location, "
            "to_location, employee FROM history ORDER BY id DESC"
        ).fetchall()

        for row in rows:
            self.history_tree.insert("", "end", values=row)

    def selected_sl(self):
        selected = self.tree.selection()
        if not selected:
            messagebox.showwarning("Select Tool", "Select a tool first.")
            return None
        return selected[0]

    def add_tool(self):
        self.tool_dialog()

    def edit_tool(self):
        sl = self.selected_sl()
        if not sl:
            return
        row = self.db.execute(
            "SELECT * FROM tools WHERE sl=?", (sl,)
        ).fetchone()
        self.tool_dialog(row)

    def tool_dialog(self, existing=None):
        win = tk.Toplevel(self.root)
        win.title("Tool Details")
        win.geometry("440x490")
        win.transient(self.root)
        win.grab_set()

        labels = [
            ("SL Number", "sl"),
            ("Tool Description", "name"),
            ("Serial Number", "serial"),
            ("Home Shelf Location", "home"),
            ("Current Location", "location"),
            ("Building", "building"),
            ("Custodian", "borrower"),
            ("Calibration Due (YYYY-MM-DD)", "due"),
        ]

        entries = {}
        for i, (label, key) in enumerate(labels):
            ttk.Label(win, text=label).grid(
                row=i, column=0, padx=12, pady=8, sticky="w")
            entry = ttk.Entry(win, width=30)
            entry.grid(row=i, column=1, padx=12, pady=8)
            entries[key] = entry

        if existing:
            values = dict(zip(
                ["sl", "name", "serial", "home", "location",
                 "building", "borrower", "due", "status"],
                existing
            ))
            for key, entry in entries.items():
                entry.insert(0, values.get(key, ""))

        ttk.Label(win, text="Status").grid(
            row=8, column=0, padx=12, pady=8, sticky="w")
        status = tk.StringVar(
            value=existing[8] if existing else "Available")
        ttk.Combobox(
            win, textvariable=status,
            values=["Available", "Loaned", "At Calibration", "Missing"],
            state="readonly", width=27
        ).grid(row=8, column=1, padx=12, pady=8)

        def save():
            data = {key: entry.get().strip()
                    for key, entry in entries.items()}

            if not data["sl"] or not data["name"] or not data["due"]:
                messagebox.showerror(
                    "Missing Information",
                    "SL Number, description, and calibration date are required.",
                    parent=win
                )
                return

            try:
                date.fromisoformat(data["due"])
            except ValueError:
                messagebox.showerror(
                    "Invalid Date", "Use YYYY-MM-DD.", parent=win)
                return

            try:
                self.db.execute("""
                    INSERT OR REPLACE INTO tools
                    VALUES (?,?,?,?,?,?,?,?,?)
                """, (
                    data["sl"], data["name"], data["serial"],
                    data["home"], data["location"], data["building"],
                    data["borrower"], data["due"], status.get()
                ))
                self.db.commit()
                win.destroy()
                self.refresh()
            except sqlite3.Error as error:
                messagebox.showerror("Database Error", str(error))

        ttk.Button(win, text="Save Tool", command=save).grid(
            row=9, column=1, padx=12, pady=18, sticky="e")

    def delete_tool(self):
        sl = self.selected_sl()
        if not sl:
            return

        if messagebox.askyesno(
            "Confirm Delete", f"Delete tool {sl}?"
        ):
            self.db.execute("DELETE FROM tools WHERE sl=?", (sl,))
            self.db.commit()
            self.refresh()

    def scan_tool(self, event=None):
        sl = self.scan_var.get().strip()
        self.scan_var.set("")

        row = self.db.execute(
            "SELECT sl FROM tools WHERE sl=?", (sl,)
        ).fetchone()

        if row:
            self.tree.selection_set(sl)
            self.tree.focus(sl)
            self.tree.see(sl)
            self.fields["sl"].delete(0, "end")
            self.fields["sl"].insert(0, sl)
            self.tabs.select(self.inventory_tab)
        else:
            messagebox.showwarning(
                "Not Found", f"No tool found for barcode: {sl}")

    def record_movement(self):
        sl = self.fields["sl"].get().strip()
        employee = self.fields["employee"].get().strip()
        building = self.fields["building"].get().strip()
        location = self.fields["location"].get().strip()
        action = self.action.get()

        row = self.db.execute(
            "SELECT home, location, building FROM tools WHERE sl=?",
            (sl,)
        ).fetchone()

        if not row:
            messagebox.showerror("Tool Not Found", "Enter a valid SL Number.")
            return

        if not employee:
            messagebox.showerror(
                "Missing Employee", "Enter the employee or custodian.")
            return

        home, old_location, old_building = row

        if action == "Return to Home Location":
            location = home
            building = old_building
            borrower = ""
            status = "Available"
        elif action == "Send to Calibration":
            location = location or "Calibration Room"
            building = building or old_building
            borrower = employee
            status = "At Calibration"
        else:
            if not location or not building:
                messagebox.showerror(
                    "Missing Destination",
                    "Enter a building and destination location.")
                return
            borrower = employee
            status = "Loaned"

        self.db.execute("""
            UPDATE tools
            SET location=?, building=?, borrower=?, status=?
            WHERE sl=?
        """, (location, building, borrower, status, sl))

        self.db.execute("""
            INSERT INTO history
            (sl, action, from_location, to_location, employee, event_date)
            VALUES (?,?,?,?,?,?)
        """, (
            sl, action,
            f"{old_building} / {old_location}",
            f"{building} / {location}",
            employee,
            date.today().isoformat()
        ))

        self.db.commit()
        self.refresh()
        messagebox.showinfo(
            "Movement Recorded",
            f"{sl} successfully updated.\nNew location: {location}"
        )

    def calibration_report(self):
        rows = self.db.execute(
            "SELECT sl, name, due, location FROM tools ORDER BY due"
        ).fetchall()

        lines = ["CALIBRATION REPORT", "=" * 55]
        for sl, name, due, location in rows:
            try:
                days = (date.fromisoformat(due) - date.today()).days
            except Exception:
                days = 99999

            if days < 0:
                label = f"OVERDUE by {abs(days)} days"
            elif days <= 30:
                label = f"DUE IN {days} days"
            else:
                label = f"{days} days remaining"

            lines.append(
                f"{sl} | {name} | {due} | {label} | {location}"
            )

        win = tk.Toplevel(self.root)
        win.title("Calibration Dashboard")
        win.geometry("850x450")
        box = tk.Text(win, wrap="none", font=("Consolas", 10))
        box.pack(fill="both", expand=True, padx=10, pady=10)
        box.insert("1.0", "\n".join(lines))
        box.config(state="disabled")

    def print_record(self):
        sl = self.selected_sl()
        if not sl:
            return

        row = self.db.execute(
            "SELECT * FROM tools WHERE sl=?", (sl,)
        ).fetchone()

        if not row:
            return

        win = tk.Toplevel(self.root)
        win.title("Tool Record")
        win.geometry("450x400")

        text = tk.Text(win, font=("Consolas", 11), padx=15, pady=15)
        text.pack(fill="both", expand=True)

        labels = [
            "SL Number", "Description", "Serial Number",
            "Home Location", "Current Location", "Building",
            "Custodian", "Calibration Due", "Status"
        ]
        for label, value in zip(labels, row):
            text.insert("end", f"{label}: {value}\n\n")

        text.config(state="disabled")


if __name__ == "__main__":
    root = tk.Tk()
    app = ToolTrack(root)
    root.mainloop()



    def build_storage(self):
        """Build the two-rack, six-shelf storage visualization."""

        ttk.Label(
            self.storage_tab,
            text="Physical Storage Layout",
            font=("Segoe UI", 18, "bold")
        ).pack(anchor="w", pady=(0, 5))

        ttk.Label(
            self.storage_tab,
            text="Select a shelf to view its tools. Select a tool in Inventory "
                 "to move it to the selected shelf.",
            foreground="#526174"
        ).pack(anchor="w", pady=(0, 15))

        main = ttk.Frame(self.storage_tab)
        main.pack(fill="both", expand=True)

        # LEFT SIDE: Physical racks
        rack_frame = ttk.Frame(main)
        rack_frame.pack(side="left", fill="y", padx=(0, 20))

        self.shelf_buttons = {}
        self.selected_shelf = "R1-S01"

        for rack in range(1, 3):
            rack_box = ttk.LabelFrame(
                rack_frame,
                text=f" RACK {rack} ",
                padding=10
            )
            rack_box.pack(fill="x", pady=8)

            for shelf in range(6, 0, -1):
                code = f"R{rack}-S{shelf:02d}"

                btn = tk.Button(
                    rack_box,
                    text=f"{code}   |   Loading...",
                    width=27,
                    height=2,
                    font=("Segoe UI", 10, "bold"),
                    bg="#e4e9ef",
                    fg="#17283f",
                    activebackground="#b8c8dc",
                    relief="raised",
                    command=lambda c=code: self.select_shelf(c)
                )
                btn.pack(fill="x", pady=3)

                self.shelf_buttons[code] = btn

        # RIGHT SIDE: Shelf contents
        detail = ttk.Frame(main)
        detail.pack(side="left", fill="both", expand=True)

        self.shelf_title = ttk.Label(
            detail,
            text="R1-S01",
            font=("Segoe UI", 16, "bold")
        )
        self.shelf_title.pack(anchor="w", pady=5)

        self.shelf_count = ttk.Label(
            detail,
            text="0 tools stored"
        )
        self.shelf_count.pack(anchor="w", pady=(0, 10))

        columns = ("sl", "name", "serial", "status", "borrower")

        self.shelf_tree = ttk.Treeview(
            detail,
            columns=columns,
            show="headings",
            height=15
        )

        headings = {
            "sl": "SL NUMBER",
            "name": "TOOL DESCRIPTION",
            "serial": "SERIAL NUMBER",
            "status": "STATUS",
            "borrower": "CUSTODIAN"
        }

        for col in columns:
            self.shelf_tree.heading(col, text=headings[col])
            self.shelf_tree.column(col, width=115, anchor="w")

        self.shelf_tree.pack(fill="both", expand=True)

        # Move tool controls
        move_frame = ttk.LabelFrame(
            detail,
            text=" Move Tool to Selected Shelf ",
            padding=12
        )
        move_frame.pack(fill="x", pady=12)

        ttk.Label(
            move_frame,
            text="Employee recording movement:"
        ).pack(anchor="w")

        self.storage_employee = ttk.Entry(move_frame, width=35)
        self.storage_employee.pack(anchor="w", pady=5)

        ttk.Button(
            move_frame,
            text="Move Selected Inventory Tool Here",
            command=self.move_tool_to_shelf
        ).pack(anchor="w", pady=5)

        # Search by barcode / SL number
        search_frame = ttk.LabelFrame(
            detail,
            text=" Find Tool Location ",
            padding=10
        )
        search_frame.pack(fill="x")

        self.storage_search = ttk.Entry(search_frame, width=30)
        self.storage_search.pack(side="left", padx=5)

        self.storage_search.bind(
            "<Return>",
            self.find_storage_tool
        )

        ttk.Button(
            search_frame,
            text="Find Tool",
            command=self.find_storage_tool
        ).pack(side="left", padx=5)

        self.refresh_storage()

    def get_shelf_code(self, location):
        """
        Convert location codes into standardized rack/shelf codes.

        Supports:
        R1-S01
        R1-B01-S01
        R2-B02-S06

        Locations such as Calibration Room are not rack shelves.
        """

        if not location:
            return None

        parts = location.strip().upper().split("-")

        if len(parts) not in (2, 3):
            return None

        rack_part = parts[0]
        shelf_part = parts[-1]

        if rack_part not in ("R1", "R2"):
            return None

        if not shelf_part.startswith("S"):
            return None

        try:
            shelf_number = int(shelf_part[1:])
        except ValueError:
            return None

        if not 1 <= shelf_number <= 6:
            return None

        return f"{rack_part}-S{shelf_number:02d}"

    def refresh_storage(self):
        """Update shelf colors and tool counts from SQLite."""

        if not hasattr(self, "shelf_buttons"):
            return

        rows = self.db.execute(
            "SELECT sl, location FROM tools"
        ).fetchall()

        counts = {
            f"R{rack}-S{shelf:02d}": 0
            for rack in range(1, 3)
            for shelf in range(1, 7)
        }

        for sl, location in rows:
            shelf_code = self.get_shelf_code(location)

            if shelf_code:
                counts[shelf_code] += 1

        for code, button in self.shelf_buttons.items():
            count = counts[code]

            if count:
                button.config(
                    text=f"{code}   |   {count} tool(s)",
                    bg="#d5f0df",
                    fg="#176b38"
                )
            else:
                button.config(
                    text=f"{code}   |   EMPTY",
                    bg="#e4e9ef",
                    fg="#526174"
                )

        self.select_shelf(self.selected_shelf)

    def select_shelf(self, shelf_code):
        """Display every tool currently assigned to a shelf."""

        self.selected_shelf = shelf_code
        self.shelf_title.config(
            text=f"Selected Location: {shelf_code}"
        )

        for item in self.shelf_tree.get_children():
            self.shelf_tree.delete(item)

        rows = self.db.execute(
            "SELECT sl, name, serial, status, borrower, location "
            "FROM tools ORDER BY name"
        ).fetchall()

        count = 0

        for sl, name, serial, status, borrower, location in rows:
            if self.get_shelf_code(location) == shelf_code:
                self.shelf_tree.insert(
                    "",
                    "end",
                    values=(sl, name, serial, status, borrower)
                )
                count += 1

        self.shelf_count.config(
            text=f"{count} tool(s) assigned to this shelf"
        )

        # Highlight the selected shelf
        for code, button in self.shelf_buttons.items():
            if code == shelf_code:
                button.config(
                    relief="sunken",
                    bd=4
                )
            else:
                button.config(
                    relief="raised",
                    bd=1
                )

    def move_tool_to_shelf(self):
        """Move the selected inventory tool to the selected shelf."""

        selected = self.tree.selection()

        if not selected:
            messagebox.showwarning(
                "Select Tool",
                "Go to Inventory and select a tool first."
            )
            return

        employee = self.storage_employee.get().strip()

        if not employee:
            messagebox.showwarning(
                "Employee Required",
                "Enter the employee recording this movement."
            )
            return

        sl = selected[0]

        row = self.db.execute(
            "SELECT building, location, borrower, status "
            "FROM tools WHERE sl=?",
            (sl,)
        ).fetchone()

        if not row:
            return

        building, old_location, old_borrower, old_status = row

        new_location = self.selected_shelf

        if self.get_shelf_code(old_location) == new_location:
            messagebox.showinfo(
                "Already Stored",
                f"{sl} is already assigned to {new_location}."
            )
            return

        if not messagebox.askyesno(
            "Confirm Shelf Movement",
            f"Move {sl} to {new_location}?"
        ):
            return

        try:
            self.db.execute("""
                UPDATE tools
                SET location=?,
                    borrower='',
                    status='Available'
                WHERE sl=?
            """, (new_location, sl))

            self.db.execute("""
                INSERT INTO history
                (sl, action, from_location, to_location,
                 employee, event_date)
                VALUES (?, ?, ?, ?, ?, ?)
            """, (
                sl,
                "Storage Shelf Movement",
                f"{building} / {old_location}",
                f"{building} / {new_location}",
                employee,
                date.today().isoformat()
            ))

            self.db.commit()

            self.refresh()
            self.refresh_storage()

            messagebox.showinfo(
                "Movement Complete",
                f"{sl} is now stored at {new_location}."
            )

        except sqlite3.Error as error:
            self.db.rollback()
            messagebox.showerror(
                "Database Error",
                str(error)
            )

    def find_storage_tool(self, event=None):
        """Find a tool and highlight its physical storage shelf."""

        sl = self.storage_search.get().strip()

        if not sl:
            return

        row = self.db.execute(
            "SELECT location FROM tools WHERE sl=?",
            (sl,)
        ).fetchone()

        if not row:
            messagebox.showwarning(
                "Tool Not Found",
                f"No tool found with SL Number {sl}."
            )
            return

        shelf_code = self.get_shelf_code(row[0])

        if not shelf_code:
            messagebox.showinfo(
                "Tool Location",
                f"{sl} is currently located at: {row[0]}\n\n"
                "It is not assigned to one of the 12 rack shelves."
            )
            return

        self.select_shelf(shelf_code)

        for item in self.shelf_tree.get_children():
            values = self.shelf_tree.item(item, "values")

            if values[0] == sl:
                self.shelf_tree.selection_set(item)
                self.shelf_tree.focus(item)
                self.shelf_tree.see(item)
                break

        self.tabs.select(self.storage_tab)

        messagebox.showinfo(
            "Tool Located",
            f"{sl} is located at {shelf_code}."
        )

