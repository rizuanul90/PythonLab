# Update a File Through a Python Algorithm

## Project Description

At my organization, access to restricted content is controlled with an allow list of IP addresses stored in `allow_list.txt`. A separate remove list identifies IP addresses that should no longer have access. I created an algorithm to automate updating the file by removing revoked IP addresses.

---

## Step 1 — Open the File that Contains the Allow List

I assigned the file name as a string to the `import_file` variable, then used a `with` statement to open it:

```python
import_file = "allow_list.txt"

with open(import_file, "r") as file:
    pass
```

The `with` statement automatically closes the file after exiting the block, preventing resource leaks. The `"r"` argument opens the file in read mode.

---

## Step 2 — Read the File Contents

I used the `.read()` method to convert the file contents into a string:

```python
with open(import_file, "r") as file:
    ip_addresses = file.read()
```

This stores all IP addresses as a single string in the variable `ip_addresses`.

---

## Step 3 — Convert the String into a List

To remove individual IPs, I converted the string into a list using `.split()`:

```python
ip_addresses = ip_addresses.split()
```

By default, `.split()` separates on whitespace, turning each IP address into its own list element.

---

## Step 4 — Iterate Through the Remove List

I used a `for` loop to iterate through each IP address in the remove list:

```python
for element in remove_list:
    pass
```

---

## Step 5 — Remove IP Addresses on the Remove List

Inside the loop, I added a conditional check before calling `.remove()` to avoid a `ValueError` if the IP isn't found:

```python
for element in remove_list:
    if element in ip_addresses:
        ip_addresses.remove(element)
```

---

## Step 6 — Update the File with the Revised List

I converted the updated list back to a string with `.join()`, then overwrote the file using write mode `"w"`:

```python
ip_addresses = "\n".join(ip_addresses)

with open(import_file, "w") as file:
    file.write(ip_addresses)
```

---

## Full Algorithm

```python
import_file = "allow_list.txt"

# Open and read the file
with open(import_file, "r") as file:
    ip_addresses = file.read()

# Convert string to list
ip_addresses = ip_addresses.split()

# Remove revoked IPs
for element in remove_list:
    if element in ip_addresses:
        ip_addresses.remove(element)

# Convert back to string and rewrite the file
ip_addresses = "\n".join(ip_addresses)

with open(import_file, "w") as file:
    file.write(ip_addresses)
```

---

## Summary

This algorithm opens `allow_list.txt`, reads and parses the IP addresses into a list, removes any address found in `remove_list`, then writes the updated list back to the file — revoking access for unauthorized IPs automatically.

| Method | Purpose |
|---|---|
| `open(file, "r")` | Opens the file in read mode |
| `.read()` | Reads file contents into a string |
| `.split()` | Converts the string into a list |
| `for … in` | Iterates through the remove list |
| `.remove()` | Removes a matching IP from the list |
| `"\n".join()` | Converts the list back to a string |
| `open(file, "w")` | Opens the file in write mode to overwrite it |
