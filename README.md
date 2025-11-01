result = []

def divider(a, b):
    try:
        if a < b:
            raise ValueError("a меньше b")
        if b > 100:
            raise IndexError("b больше 100")
        return a / b
    except ZeroDivisionError:
        print("Ошибка: деление на ноль")
    except ValueError as e:
        print("Ошибка:", e)
    except IndexError as e:
        print("Ошибка:", e)
    except Exception as e:
        print("Другая ошибка:", e)

data = {10: 2, 2: 5, "123": 4, 18: 0, 8: 4}

for key in data:
    res = divider(key, data[key])
    if res is not None:
        result.append(res)

print("Результат:", result)
