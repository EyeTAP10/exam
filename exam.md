
## ข้อที่ 1
```python
def mystery_function(n):
    result = 0
    for i in range(1, n + 1):
        if i % 2 == 0:
            result += i
        else:
            result -= i
    return result

print(mystery_function(5))
```
**คำถาม:** ผลลัพธ์ที่แสดงบนหน้าจอคืออะไร? 

---

## ข้อที่ 2
```javascript
function calculateSum(arr) {
    let sum = 0;
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] > 10) {
            sum += arr[i] * 2;
        } else {
            sum += arr[i];
        }
    }
    return sum;
}

console.log(calculateSum([5, 15, 8, 20, 3]));
```
**คำถาม:** ผลลัพธ์ที่แสดงในคอนโซลคืือะไร?

---

## ข้อที่ 3
```python
def pattern_check(text):
    vowels = "aeiou"
    count = 0
    for char in text. lower():
        if char in vowels:
            count += 1
    return count >= len(text) / 2

print(pattern_check("Hello"))
print(pattern_check("Beautiful"))
```
**คำถาม:** ผลลัพธ์ที่แสดงบนหน้าจอคืออะไร?  (แต่ละบรรทัด)

---

## ข้อที่ 4
```javascript
let numbers = [1, 2, 3, 4, 5];
let result = numbers.map(x => x * x).filter(x => x % 2 === 0);
console.log(result);
console.log(result.length);
```
**คำถาม:** ผลลัพธ์ที่แสดงในคอนโซลคืออะไร?  (แต่ละบรรทัด)

---

## ข้อที่ 5
```python
class Counter:
    def __init__(self):
        self.value = 0
    
    def increment(self, step=1):
        self.value += step
        return self.value
    
    def reset(self):
        self.value = 0

counter = Counter()
print(counter.increment())
print(counter.increment(3))
print(counter.increment())
counter.reset()
print(counter.value)
```
**คำถาม:** ผลลัพธ์ที่แสดงบนหน้าจอคืออะไร? (แต่ละบรรทัด)

---

## ข้อที่ 6
```javascript
function fibonacci(n) {
    if (n <= 1) return n;
    
    let a = 0, b = 1;
    for (let i = 2; i <= n; i++) {
        let temp = a + b;
        a = b;
        b = temp;
    }
    return b;
}

console.log(fibonacci(0));
console.log(fibonacci(1)); 
console.log(fibonacci(5));
console.log(fibonacci(7));
```
**คำถาม:** ผลลัพธ์ที่แสดงในคอนโซลคืออะไร? (แต่ละบรรทัด)

---

## ข้อที่ 7
```python
def process_list(data):
    result = []
    for item in data:
        if isinstance(item, str):
            result.append(item.upper())
        elif isinstance(item, int) and item > 0:
            result.append(item ** 2)
        else:
            result.append(0)
    return result

mixed_data = ["hello", -5, 3, "world", 0, 4. 5, 2]
print(process_list(mixed_data))
```
**คำถาม:** ผลลัพธ์ที่แสดงบนหน้าจอคืออะไร? 

---

## ข้อที่ 8
```javascript
function findMax(matrix) {
    let max = matrix[0][0];
    for (let i = 0; i < matrix.length; i++) {
        for (let j = 0; j < matrix[i]. length; j++) {
            if (matrix[i][j] > max) {
                max = matrix[i][j];
            }
        }
    }
    return max;
}

let grid = [
    [1, 5, 3],
    [9, 2, 8],
    [4, 7, 6]
];

console.log(findMax(grid));
```
**คำถาม:** ผลลัพธ์ที่แสดงในคอนโซลคืออะไร?

---

## ข้อที่ 9
```python
def recursive_sum(n):
    if n <= 0:
        return 0
    elif n == 1:
        return 1
    else:
        return n + recursive_sum(n - 2)

print(recursive_sum(1))
print(recursive_sum(4))  
print(recursive_sum(6))
print(recursive_sum(0))
```
**คำถาม:** ผลลัพธ์ที่แสดงบนหน้าจอคืออะไร?  (แต่ละบรรทัด)

---

## ข้อที่ 10
```javascript
function stringManipulation(str) {
    let result = "";
    for (let i = 0; i < str.length; i++) {
        if (i % 2 === 0) {
            result += str[i].toUpperCase();
        } else {
            result += str[i].toLowerCase();
        }
    }
    return result;
}

console.log(stringManipulation("JavaScript"));
console.log(stringManipulation("PYTHON"));
console.log(stringManipulation("coding"));
```
**คำถาม:** ผลลัพธ์ที่แสดงในคอนโซลคืออะไร?  (แต่ละบรรทัด)

---
