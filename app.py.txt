from flask import Flask, jsonify
import os
app = Flask(_name_)
# Grocery products
products = [
    {"id":1, "name": "Rice", "price":60},
    {"id":2, "name": "Milk", "price":30},
    {"id":3, "name": "Sugar", "price":45},
    {"id":4, "name": "Tomatoes", "price":40},
    {"id":5, "name": "Potatoes", "price":35},
]
cart = []
orders = []

# Home page
@app.route("/")
def home():
    return """
    <h1>ONLINE GROCERY DELIVERY</h1>
    <h2>Welcome to grocery store</h2>
    <p>Python flask cloud application</p>
    <a href="/products">View products</a><br><br>
    <a href="/orders">Place order</a>
    """

#view products
@app.route("/products")
def view products():\
    return jsonify(products)

#add rice to cart
@app.route("/cart")
def add_cart():
    cart.append(products[0])
    return jsonify({
        "message": "rice added to cart",
        "cart": cart
    })

#place order
@app.route("/orders")
def place_order():
    if not cart:
        return jsonify({"message": "Cart is empty"})
    total = sum(item["price"] for item in cart)
    order = {
        "order_id": len(orders) + 1,
        "total": total,
        "status": "order confirmed"
    }
    orders.append(order)  
    cart.clear()
    return jsonify(order)

#run application
if _name_ == "_main_":
    app.run(
        host="0.0.0.0",
        port=int(os.environ.get("PORT",5000))
    )









