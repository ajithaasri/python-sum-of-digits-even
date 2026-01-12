# python-sum-of-digits-even

# Python program to display all integers from 100 to 200 whose sum of digits is even

for i in range(100, 201):  # Include 200
    num = i
    total = 0

    # Calculate sum of digits
    while num != 0:
        digit = num % 10
        total += digit
        num = num // 10

    # Check if sum of digits is even
    if total % 2 == 0:
        print(i, end=" ")


OUTPUT:

100 102 104 106 108 111 113 115 117 119 120 122 124 126 128 132 134 136 138 141 ...
