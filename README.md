# QSP drive  

def apply_movements(initial, movements):
    stock = initial.copy()
    rejected = []

    for i, (sku, delta) in enumerate(movements):
        new_balance = stock.get(sku, 0) + delta
        if new_balance < 0:
            rejected.append(i)
        else:
            stock[sku] = new_balance

    return stock, rejected


initial = {"A": 5, "B": 2}
movements = [("A", -3), ("B", -5), ("C", 4), ("A", -3), ("C", -4)]
assert apply_movements(initial, movements) == ({"A": 2, "B": 2, "C": 0}, [1, 3])
assert initial == {"A": 5, "B": 2}
assert movements == [("A", -3), ("B", -5), ("C", 4), ("A", -3), ("C", -4)]
assert apply_movements({}, [("X", -1)]) == ({}, [0])
assert apply_movements({}, [("X", 0)]) == ({"X": 0}, [])
