# assignment-4-Ai
def sort_by_key_manual(data, key):
    # Implement bubble sort manually
    for i in range(len(data)):
        for j in range(0, len(data)-i-1):
            if data[j][key] > data[j+1][key]:
                data[j], data[j+1] = data[j+1], data[j]
    return data

# Example usage
people = [
    {"name": "Alice", "age": 30},
    {"name": "Bob", "age": 25},
    {"name": "Charlie", "age": 35}
]

sorted_people_manual = sort_by_key_manual(people, "age")
print(sorted_people_manual)
