# Possible Error Situations
## 1. Integer bigger than its range
(e.g. 2147483648, -2147483649)

### solution

A) strncmp(original str, atoi->itoa str, strlen(atoi->itoa str))

## 2. Duplicated number

### solution

A) sort in O(n*logn) algorithm and compare near two numbers

B) check rest of array -> 1...(n-1) : O(n^2)

## 3. Empty string ("")

### solution

A) check first (iterate *argv[i] == NULL)

## 4. Invalid characters 
(-a, 1-4 ...) : **space or NULL should come after digits**

### solution

