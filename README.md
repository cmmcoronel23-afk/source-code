# source-code
this is the code
import tkinter as tk
from tkinter import messagebox

# 1. Divide and Conquer Algorithm
def find_min_dnc(arr, low, high):
    if low == high:
        return arr[low]
    
    mid = (low + high) // 2
    
    min_left = find_min_dnc(arr, low, mid)
    min_right = find_min_dnc(arr, mid + 1, high)
    
    return min(min_left, min_right)

# 2. GUI Logic (Button Click Function)
def find_minimum_button_click():
    input_text = entry_array.get()
    
    try:
        array_elements = [int(x.strip()) for x in input_text.split(',') if x.strip()]
        
        if not array_elements:
            result_label.config(text="Result: Array is empty.")
            return

        min_element = find_min_dnc(array_elements, 0, len(array_elements) - 1)
        
        result_label.config(text=f"Result: The minimum element is **{min_element}**")

    except ValueError:
        messagebox.showerror("Invalid Input", "Please enter valid, comma-separated integers.")
    except Exception as e:
        messagebox.showerror("Error", f"An error occurred: {e}")

# 3. Tkinter Window Setup
root = tk.Tk()
root.title("Min Element Finder (Divide and Conquer)")
root.geometry("400x200")

header_label = tk.Label(root, text="Finding The Minimum of Element in an Array\nusing Divide and Conquer", font=("Arial", 12, "bold"))
header_label.pack(pady=10)

input_frame = tk.Frame(root)
input_frame.pack(pady=5)

input_label = tk.Label(input_frame, text="Enter array elements (comma-separated):")
input_label.pack(side=tk.LEFT)

entry_array = tk.Entry(input_frame, width=30)
entry_array.pack(side=tk.LEFT, padx=5)

ndfi_button = tk.Button(root, text="Find Minimum", command=find_minimum_button_click, bg="lightblue")
find_button.pack(pady=10)

result_label = tk.Label(root, text="Result: ", font=("Arial", 10))
result_label.pack(pady=5)

root.mainloop()
