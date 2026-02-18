
Q1. Sum of Digits: Given an integer N, print the sum of its digits.

n = int(input("Enter a number: "))
sum_digits = 0

n = abs(n)   # Handle negative numbers

while n > 0:
    digit = n % 10
    sum_digits += digit
    n = n // 10

print("Sum of digits:", sum_digits)



• Q2. Reverse a Number: Reverse the given integer without converting to string.#include <stdio.h>

int main() {
    int n, rev = 0, digit;
    
    printf("Enter a number: ");
    scanf("%d", &n);

    int negative = 0;
    if (n < 0) {
        negative = 1;
        n = -n;
    }

    while (n != 0) {
        digit = n % 10;
        rev = rev * 10 + digit;
        n = n / 10;
    }

    if (negative)
        rev = -rev;

    printf("Reversed number: %d", rev);

    return 0;
}

3. Armstrong Number

n = int(input("Enter a number: "))
temp = n
digits = len(str(n))
sum_val = 0

while temp > 0:
    digit = temp % 10
    sum_val += digit ** digits
    temp //= 10

if sum_val == n:
    print("Armstrong Number")
else:
    print("Not Armstrong")


,🗼4. Fibonacci Series (First N Numbers)

n = int(input("Enter N: "))

a, b = 0, 1
for i in range(n):
    print(a, end=" ")
    a, b = b, a + b

🗼5. Prime Count (1 to N)

n = int(input("Enter N: "))
count = 0

for num in range(2, n+1):
    prime = True
    for i in range(2, int(num**0.5)+1):
        if num % i == 0:
            prime = False
            break
    if prime:
        count += 1

print("Total prime numbers:", count)



🗼6. Even or Odd Function

def check_even_odd(n):
    if n % 2 == 0:
        return "Even"
    else:
        return "Odd"

print(check_even_odd(10)



7. Factorial Function


def factorial(n):
    fact = 1
    for i in range(1, n+1):
        fact *= i
    return fact

print(factorial(5))


8. Largest of Three
🗼
def largest(a, b, c):
    return max(a, b, c)

print(largest(10, 25, 15))


9. Count Vowels

def count_vowels(s):
    count = 0
    vowels = "aeiouAEIOU"
    for char in s:
        if char in vowels:
            count += 1
    return count

print(count_vowels("Hello


10. Simple Calculator (Menu Driven)

def add(a, b): return a + b
def sub(a, b): return a - b
def mul(a, b): return a * b
def div(a, b): return a / b

print("1.Add 2.Subtract 3.Multiply 4.Divide")
choice = int(input("Enter choice: "))
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

if choice == 1:
    print(add(a, b))
elif choice == 2:
    print(sub(a, b))
elif choice == 3:
    print(mul(a, b))
elif choice == 4:
    print(div(a, b))
else:
    print("Invalid Choice")