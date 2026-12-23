
import streamlit as st
import sqlite3
import pandas as pd
from datetime import date, timedelta

# ---------------- PAGE CONFIGURATION ----------------

st.set_page_config(
    page_title="Food Expiry Tracker",
    page_icon="🍎",
    layout="wide"
)

# ---------------- DATABASE ----------------

DB_NAME = "food_tracker.db"

def get_connection():
    return sqlite3.connect(DB_NAME, check_same_thread=False)

def create_table():
    conn = get_connection()
    conn.execute("""
        CREATE TABLE IF NOT EXISTS food_items (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            category TEXT,
            quantity REAL,
            unit TEXT,
            purchase_date TEXT,
            expiry_date TEXT
        )
    """)
    conn.commit()
    conn.close()

def add_food(name, category, quantity, unit,
             purchase_date, expiry_date):
    conn = get_connection()
    conn.execute("""
        INSERT INTO food_items
        (name, category, quantity, unit,
         purchase_date, expiry_date)
        VALUES (?, ?, ?, ?, ?, ?)
    """, (
        name, category, quantity, unit,
        str(purchase_date), str(expiry_date)
    ))
    conn.commit()
    conn.close()

def get_food():
    conn = get_connection()
    df = pd.read_sql_query(
        "SELECT * FROM food_items ORDER BY expiry_date",
        conn
    )
    conn.close()
    return df

def delete_food(item_id):
    conn = get_connection()
    conn.execute(
        "DELETE FROM food_items WHERE id = ?",
        (item_id,)
    )
    conn.commit()
    conn.close()

def update_food(item_id, name, category, quantity,
                unit, purchase_date, expiry_date):
    conn = get_connection()
    conn.execute("""
        UPDATE food_items
        SET name=?, category=?, quantity=?,
            unit=?, purchase_date=?, expiry_date=?
        WHERE id=?
    """, (
        name, category, quantity, unit,
        str(purchase_date), str(expiry_date), item_id
    ))
    conn.commit()
    conn.close()

create_table()

# ---------------- EXPIRY STATUS ----------------

def get_status(expiry_date):
    expiry = date.fromisoformat(str(expiry_date))
    remaining = (expiry - date.today()).days

    if remaining < 0:
        return "Expired"
    elif remaining == 0:
        return "Expires Today"
    elif remaining <= 3:
        return "Expiring Soon"
    else:
        return "Fresh"

# ---------------- CUSTOM DESIGN ----------------

st.markdown("""
<style>
.main {
    background-color: #f7faf7;
}
h1 {
    color: #218838;
}
div[data-testid="stMetric"] {
    background-color: #e9f7ef;
    padding: 15px;
    border-radius: 12px;
}
</style>
""", unsafe_allow_html=True)

# ---------------- SIDEBAR ----------------

st.sidebar.title("🍎 Food Tracker")

page = st.sidebar.radio(
    "Navigation",
    [
        "Dashboard",
        "Add Food",
        "Manage Food",
        "Expiry Alerts",
        "About"
    ]
)

st.sidebar.info(
    "Track your food. Reduce waste. Save money!"
)

# ---------------- DASHBOARD ----------------

if page == "Dashboard":

    st.title("🍎 Food Expiry Tracker")
    st.write("Welcome! Manage your food items and prevent food waste.")

    df = get_food()

    if not df.empty:

        df["Status"] = df["expiry_date"].apply(get_status)

        total = len(df)
        expired = len(df[df["Status"] == "Expired"])
        expiring = len(df[
            df["Status"].isin(["Expiring Soon", "Expires Today"])
        ])
        fresh = len(df[df["Status"] == "Fresh"])

    else:
        total = expired = expiring = fresh = 0

    col1, col2, col3, col4 = st.columns(4)

    col1.metric("Total Items", total)
    col2.metric("Fresh Items", fresh)
    col3.metric("Expiring Soon", expiring)
    col4.metric("Expired Items", expired)

    st.divider()

    st.subheader("📋 Food Inventory")

    if not df.empty:
        st.dataframe(
            df[[
                "id", "name", "category", "quantity",
                "unit", "purchase_date", "expiry_date", "Status"
            ]],
            use_container_width=True,
            hide_index=True
        )

        st.subheader("📊 Food Category Distribution")

        category_count = df["category"].value_counts()
        st.bar_chart(category_count)

    else:
        st.info("No food items added yet. Go to Add Food to get started.")

# ---------------- ADD FOOD ----------------

elif page == "Add Food":

    st.title("➕ Add New Food Item")
    st.write("Enter your food product details below.")

    with st.form("food_form"):

        name = st.text_input("Food Name")

        category = st.selectbox(
            "Category",
            [
                "Fruits",
                "Vegetables",
                "Dairy Products",
                "Meat",
                "Grains",
                "Snacks",
                "Beverages",
                "Other"
            ]
        )

        col1, col2 = st.columns(2)

        with col1:
            quantity = st.number_input(
                "Quantity",
                min_value=0.1,
                value=1.0,
                step=0.5
            )

            purchase = st.date_input(
                "Purchase Date",
                value=date.today()
            )

        with col2:
            unit = st.selectbox(
                "Unit",
                ["Kg", "Grams", "Litres", "Packets", "Pieces", "Bottles"]
            )

            expiry = st.date_input(
                "Expiry Date",
                value=date.today() + timedelta(days=7)
            )

        submitted = st.form_submit_button(
            "Save Food Item",
            use_container_width=True
        )

        if submitted:

            if not name.strip():
                st.error("Please enter the food name.")

            elif expiry < purchase:
                st.error("Expiry date cannot be before purchase date.")

            else:
                add_food(
                    name.strip(), category, quantity,
                    unit, purchase, expiry
                )

                st.success(f"{name} added successfully!")
                st.rerun()

# ---------------- MANAGE FOOD ----------------

elif page == "Manage Food":

    st.title("📝 Manage Food Items")

    df = get_food()

    if df.empty:
        st.info("No food items available.")
    else:

        item_options = {
            f"{row['name']} (ID: {row['id']})": row["id"]
            for _, row in df.iterrows()
        }

        selected = st.selectbox(
            "Select Food Item",
            list(item_options.keys())
        )

        item_id = item_options[selected]
        item = df[df["id"] == item_id].iloc[0]

        st.subheader("Edit Food Details")

        with st.form("edit_form"):

            name = st.text_input("Food Name", value=item["name"])

            categories = [
                "Fruits", "Vegetables", "Dairy Products",
                "Meat", "Grains", "Snacks", "Beverages", "Other"
            ]

            category = st.selectbox(
                "Category",
                categories,
                index=categories.index(item["category"])
                if item["category"] in categories else 0
            )

            quantity = st.number_input(
                "Quantity",
                min_value=0.1,
                value=max(0.1, float(item["quantity"]))
            )

            units = [
                "Kg", "Grams", "Litres",
                "Packets", "Pieces", "Bottles"
            ]

            unit = st.selectbox(
                "Unit",
                units,
                index=units.index(item["unit"])
                if item["unit"] in units else 0
            )

            purchase = st.date_input(
                "Purchase Date",
                value=date.fromisoformat(item["purchase_date"])
            )

            expiry = st.date_input(
                "Expiry Date",
                value=date.fromisoformat(item["expiry_date"])
            )

            update = st.form_submit_button("Update Item")

            if update:
                if not name.strip():
                    st.error("Food name is required.")
                elif expiry < purchase:
                    st.error("Expiry date cannot be before purchase date.")
                else:
                    update_food(
                        item_id, name.strip(), category,
                        quantity, unit, purchase, expiry
                    )
                    st.success("Food item updated!")
                    st.rerun()

        st.divider()

        if st.button("🗑️ Delete Selected Item"):
            delete_food(item_id)
            st.success("Food item deleted!")
            st.rerun()

# ---------------- EXPIRY ALERTS ----------------

elif page == "Expiry Alerts":

    st.title("⚠️ Food Expiry Alerts")

    df = get_food()

    if df.empty:
        st.info("No food items available.")
    else:

        df["Status"] = df["expiry_date"].apply(get_status)

        expired = df[df["Status"] == "Expired"]

        expiring = df[
            df["Status"].isin(["Expiring Soon", "Expires Today"])
        ]

        if not expired.empty:
            st.error("🚨 These food items have expired.")
            st.dataframe(
                expired[["name", "quantity", "unit", "expiry_date"]],
                use_container_width=True,
                hide_index=True
            )

        if not expiring.empty:
            st.warning("⚠️ These food items need attention.")
            st.dataframe(
                expiring[["name", "quantity", "unit", "expiry_date", "Status"]],
                use_container_width=True,
                hide_index=True
            )

        if expired.empty and expiring.empty:
            st.success("🎉 No expired or soon-to-expire food items!")

# ---------------- ABOUT ----------------

elif page == "About":

    st.title("ℹ️ About Food Expiry Tracker")

    st.write("""
    Food Expiry Tracker is a Python-based web application
    developed using Streamlit.

    The application helps users:

    - Store food product details.
    - Monitor expiry dates.
    - Identify expired food products.
    - Receive expiry warnings within the application.
    - Update and delete food inventory.
    - Reduce unnecessary food waste.

    Technology Used:

    - Python
    - Streamlit
    - SQLite Database
    - Pandas
    """)

    st.success("Eat Smart. Save Food. Reduce Waste! 🌱")
