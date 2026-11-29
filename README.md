# EXP-11: IMPLEMENTATION OF HUFFMAN CODING

## Student Details

**Name:** SARFARAZ I

**Register Number:** 212225230252

## Aim

To implement Huffman coding in Python by calculating character frequencies, constructing a Huffman tree, and generating Huffman codes for the input string.

## Software Required

- Anaconda - Python 3.7
- Python

## Algorithm

1. Get the input string.
2. Calculate the frequency of each character in the input string.
3. Create tree nodes containing each character and its corresponding frequency.
4. Sort the nodes based on their frequency and select the two nodes with the smallest frequencies.
5. Combine the two selected nodes into a new node with their combined frequency and repeat the process until a single Huffman tree is created.
6. Generate Huffman codes by traversing the Huffman tree. Assign `0` to the left branch and `1` to the right branch.
7. Store and print the Huffman code for each character.

## Python Program

```python
# Step 1: Get the input string
input_string = "SARFARAZ I"

# Step 2: Calculate frequency of each character
frequency = {}

for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]

# Step 4: Implement Huffman coding
while len(nodes) > 1:

    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]

# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):
        # If it is a leaf node
        huffman_codes[tree[0]] = code if code else "0"
    else:
        # If it is an internal node
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

# Step 6: Print characters and their Huffman codes
print("Character | Frequency | Huffman Code")
print("-------------------------------------")

for char, code in huffman_codes.items():
    display_char = "Space" if char == " " else char
    print(f"    {display_char:5} |     {frequency[char]}     |    {code}")
```

## Output

The program calculates the frequency of each character in the input string and constructs the Huffman tree.

The Huffman code assigned to each character is displayed in the following format:

<img width="216" height="197" alt="image" src="https://github.com/user-attachments/assets/16fe28dd-837c-40c7-9a49-687db7456dd9" />


Each character receives a binary Huffman code based on its position in the constructed Huffman tree.

## Result

Thus, Huffman coding was implemented successfully using Python. The character frequencies were calculated, the Huffman tree was constructed, and Huffman codes were generated and displayed successfully.
