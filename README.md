class Product:
    def __init__(self, name, price, deal_price, rating):
        self.name = name
        self.price = price
        self.deal_price = deal_price
        self.rating = rating

    def display_product_details(self):
        print("Name: {}".format(self.name))
        print("Price: {}".format(self.price))
        print("Deal Price: {}".format(self.deal_price))
        print("Rating: {}".format(self.rating))

    def get_deal_price(self):
        return self.deal_price


class Electronic(Product):
    def __init__(self, name, price, deal_price, rating, warranty):
        super().__init__(name, price, deal_price, rating)
        self.warranty = warranty

    def display_product_details(self):
        super().display_product_details()
        print("Warranty: {}".format(self.warranty))


class GroceryItem(Product):
    def __init__(self, name, price, deal_price, rating, expiry_date):
        super().__init__(name, price, deal_price, rating)
        self.expiry_date = expiry_date

    def display_product_details(self):
        super().display_product_details()
        print("Expiry Date: {}".format(self.expiry_date))


class Order:
    order_details = {
        "Normal": 0,
        "Prime": 100
    }

    def __init__(self, delivery_speed, delivery_address):
        self.items_in_cart = []
        self.delivery_speed = delivery_speed
        self.delivery_address = delivery_address

    def add_items(self, product, quantity):
        self.items_in_cart.append((product, quantity))

    def display_order_details(self):
        print("Delivery Type: {}".format(self.delivery_speed))
        print("Delivery Address: {}".format(self.delivery_address))
        print("\nProducts:")
        print("----")
        for product, quantity in self.items_in_cart:
            product.display_product_details()
            print("Quantity: {}".format(quantity))
            print("---")
        self.display_total_bill()

    def display_total_bill(self):
        total_bill = 0
        for product, quantity in self.items_in_cart:
            price = product.get_deal_price() * quantity
            total_bill += price
        total_bill += Order.order_details[self.delivery_speed]
        print("Total Bill: {}".format(total_bill))

    @classmethod
    def update_delivery_charges(cls, delivery_speed, charges):
        cls.order_details[delivery_speed] = charges


# Example usage
tv = Electronic("Laptop", 50000, 49000, 5, "12 months")
milk = GroceryItem("Milk", 50, 49, 3, "7 days")

o = Order("Prime", "Hyderabad")
o.add_items(tv, 1)
o.add_items(milk, 5)
o.display_order_details()

Order.update_delivery_charges("Prime", 9999)
o.display_order_details()

