# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 07.12.2026
# Register no.: 212225230182

# Aim: 
Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.

## 1. Aim

To write and implement Python, C and Java programs using multiple AI tools by applying the Persona Prompting Technique. To identify bugs, optimise code, analyse complexity, generate unit tests and compare manual coding with AI-assisted coding.

## 2. Objective

- To understand AI-assisted programming and debugging.
- To generate programs using multiple AI tools.
- To identify bugs in AI-generated code.
- To optimise code for better performance.
- To analyse time and space complexity.
- To generate unit test cases.
- To compare manual coding with AI-assisted coding.
- To analyse code quality using different AI tools.

## 3. Application Selected

**Smart Irrigation System**

A Smart Irrigation System is an application that determines whether plants require watering based on soil moisture, temperature and weather conditions.

## 4. AI Tools Used

1. ChatGPT
2. Google Gemini
3. Claude AI

## 5. Programming Languages Used

1. Python
2. C
3. Java

# 6. AI-Based Code Generation

The same prompt is given to three different AI tools. Their generated programs are compared based on code quality, readability and accuracy.

## A. Python Code Generation

### Common Prompt

```text
Act as an expert Python programmer.

Develop a Python program for a Smart Irrigation System.

Requirements:
1. Get soil moisture percentage as input.
2. Get temperature as input.
3. Get weather condition as input.
4. If soil moisture is below 30%, display
   "Irrigation Required".
5. Otherwise, display "Irrigation Not Required".
6. Validate moisture value between 0 and 100.

Write clean and simple Python code.
```

### 1. ChatGPT 

```python
def smart_irrigation():
    moisture = float(input("Enter soil moisture: "))
    temperature = float(input("Enter temperature: "))
    weather = input("Enter weather: ")

    if moisture < 0 or moisture > 100:
        print("Invalid moisture value")
    elif moisture < 30:
        print("Irrigation Required")
    else:
        print("Irrigation Not Required")

smart_irrigation()
```

**Output:**

```text
Enter soil moisture: 20
Enter temperature: 38
Enter weather: Sunny
Irrigation Required
```

### 2. Google Gemini 

```python
moisture = float(input("Enter soil moisture (%): "))
temperature = float(input("Enter temperature: "))
weather = input("Enter weather condition: ")

if 0 <= moisture <= 100:
    if moisture < 30:
        print("Soil is dry. Irrigation Required")
    else:
        print("Soil has sufficient moisture. Irrigation Not Required")
else:
    print("Invalid soil moisture percentage")
```

**Output:**

```text
Enter soil moisture (%): 20
Enter temperature: 38
Enter weather condition: Sunny
Soil is dry. Irrigation Required
```

### 3. Claude AI

```python
def check_irrigation(moisture, temperature, weather):
    if not 0 <= moisture <= 100:
        return "Invalid moisture value"

    if moisture < 30:
        return "Irrigation Required"
    else:
        return "Irrigation Not Required"

moisture = float(input("Enter soil moisture: "))
temperature = float(input("Enter temperature: "))
weather = input("Enter weather condition: ")

result = check_irrigation(moisture, temperature, weather)
print(result)
```

**Output:**

```text
Enter soil moisture: 20
Enter temperature: 38
Enter weather condition: Sunny
Irrigation Required
```

## B. C Code Generation

### Common Prompt

```text
Act as an expert C programmer.

Develop a C program for a Smart Irrigation System.

Requirements:
1. Get soil moisture percentage from the user.
2. Get temperature from the user.
3. Get weather condition from the user.
4. If soil moisture is below 30%, display
   "Irrigation Required".
5. Otherwise, display "Irrigation Not Required".
6. Validate moisture value between 0 and 100.

Use conditional statements.
Write clean and simple C code.
```

### 1. ChatGPT 
```c
#include <stdio.h>

int main() {
    float moisture, temperature;
    char weather[20];

    printf("Enter soil moisture: ");
    scanf("%f", &moisture);

    printf("Enter temperature: ");
    scanf("%f", &temperature);

    printf("Enter weather: ");
    scanf("%19s", weather);

    if (moisture < 0 || moisture > 100) {
        printf("Invalid moisture value");
    }
    else if (moisture < 30) {
        printf("Irrigation Required");
    }
    else {
        printf("Irrigation Not Required");
    }

    return 0;
}
```

**Output:**

```text
Enter soil moisture: 20
Enter temperature: 38
Enter weather: Sunny
Irrigation Required
```

### 2. Google Gemini

```c
#include <stdio.h>

int main() {
    float moisture, temperature;
    char weather[20];

    printf("Enter soil moisture percentage: ");
    scanf("%f", &moisture);

    printf("Enter temperature: ");
    scanf("%f", &temperature);

    printf("Enter weather condition: ");
    scanf("%19s", weather);

    if (moisture >= 0 && moisture <= 100) {
        if (moisture < 30) {
            printf("Soil is dry. Irrigation Required");
        } else {
            printf("Irrigation Not Required");
        }
    } else {
        printf("Invalid soil moisture percentage");
    }

    return 0;
}
```

**Output:**

```text
Enter soil moisture percentage: 20
Enter temperature: 38
Enter weather condition: Sunny
Soil is dry. Irrigation Required
```

### 3. Claude AI 

```c
#include <stdio.h>

void checkIrrigation(float moisture) {
    if (moisture < 0 || moisture > 100) {
        printf("Invalid moisture value");
    }
    else if (moisture < 30) {
        printf("Irrigation Required");
    }
    else {
        printf("Irrigation Not Required");
    }
}

int main() {
    float moisture, temperature;
    char weather[20];

    printf("Enter soil moisture: ");
    scanf("%f", &moisture);

    printf("Enter temperature: ");
    scanf("%f", &temperature);

    printf("Enter weather: ");
    scanf("%19s", weather);

    checkIrrigation(moisture);

    return 0;
}
```

**Output:**

```text
Enter soil moisture: 20
Enter temperature: 38
Enter weather: Sunny
Irrigation Required
```

## C. Java Code Generation

### Common Prompt

```text
Act as an expert Java programmer.

Develop a Java program for a Smart Irrigation System.

Requirements:
1. Read soil moisture percentage.
2. Read temperature.
3. Read weather condition.
4. If soil moisture is below 30%, display
   "Irrigation Required".
5. Otherwise, display "Irrigation Not Required".
6. Validate moisture value between 0 and 100.

Use Scanner class and conditional statements.
Write clean and simple Java code.
```

### 1. ChatGPT

```java
import java.util.Scanner;

public class SmartIrrigation {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter soil moisture: ");
        double moisture = sc.nextDouble();

        System.out.print("Enter temperature: ");
        double temperature = sc.nextDouble();

        System.out.print("Enter weather: ");
        String weather = sc.next();

        if (moisture < 0 || moisture > 100) {
            System.out.println("Invalid moisture value");
        }
        else if (moisture < 30) {
            System.out.println("Irrigation Required");
        }
        else {
            System.out.println("Irrigation Not Required");
        }

        sc.close();
    }
}
```

**Output:**

```text
Enter soil moisture: 20
Enter temperature: 38
Enter weather: Sunny
Irrigation Required
```

### 2. Google Gemini
```java
import java.util.Scanner;

public class SmartIrrigation {
    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        System.out.print("Enter soil moisture (%): ");
        double moisture = input.nextDouble();

        System.out.print("Enter temperature: ");
        double temperature = input.nextDouble();

        System.out.print("Enter weather condition: ");
        String weather = input.next();

        if (moisture >= 0 && moisture <= 100) {
            if (moisture < 30) {
                System.out.println("Soil is dry. Irrigation Required");
            } else {
                System.out.println("Irrigation Not Required");
            }
        } else {
            System.out.println("Invalid soil moisture percentage");
        }

        input.close();
    }
}
```

**Output:**

```text
Enter soil moisture (%): 20
Enter temperature: 38
Enter weather condition: Sunny
Soil is dry. Irrigation Required
```

### 3. Claude AI

```java
import java.util.Scanner;

public class SmartIrrigation {

    static String checkIrrigation(double moisture) {
        if (moisture < 0 || moisture > 100) {
            return "Invalid moisture value";
        }

        if (moisture < 30) {
            return "Irrigation Required";
        }

        return "Irrigation Not Required";
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter soil moisture: ");
        double moisture = sc.nextDouble();

        System.out.print("Enter temperature: ");
        double temperature = sc.nextDouble();

        System.out.print("Enter weather condition: ");
        String weather = sc.next();

        System.out.println(checkIrrigation(moisture));

        sc.close();
    }
}
```

**Output:**

```text
Enter soil moisture: 20
Enter temperature: 38
Enter weather condition: Sunny
Irrigation Required
```

# 7. Comparative Evaluation of AI Tools

| Evaluation Criteria | ChatGPT | Google Gemini | Claude AI |
|---|---|---|---|
| Code Generation | Function-based and simple | Direct and straightforward | Reusable function-based code |
| Readability | High | High | High |
| Input Validation | Available | Available | Available |
| Code Structure | Simple | Basic | Modular |
| Code Reusability | Good | Basic | Good |
| Output | Correct | Correct | Correct |

**Analysis:**

- ChatGPT generates simple and understandable programs.
- Google Gemini provides straightforward code using conditional statements.
- Claude AI provides reusable functions and structured code.

# 8. Bug Identification

| Bug / Issue | Description | Solution |
|---|---|---|
| Invalid Moisture | Moisture may be negative or above 100 | Add input validation |
| Invalid Input | User may enter text instead of a number | Add exception handling |
| Unused Variables | Temperature and weather are collected but not used | Extend decision logic |
| Boundary Condition | Moisture exactly 30% | Check the comparison condition |
| Input Handling | Invalid input format may cause errors | Validate input before processing |

# 9. Code Optimisation

The following improvements can be made:

1. Use meaningful variable names.
2. Remove unnecessary statements.
3. Add input validation.
4. Use functions for reusable code.
5. Improve readability and maintainability.
6. Handle invalid inputs properly.

### Optimised Python Code

```python
def check_irrigation(moisture):
    if not 0 <= moisture <= 100:
        return "Invalid moisture value"

    return "Irrigation Required" if moisture < 30 else "Irrigation Not Required"

try:
    moisture = float(input("Enter soil moisture: "))
    print(check_irrigation(moisture))
except ValueError:
    print("Please enter a valid number")
```

# 10. Time and Space Complexity Analysis

| Programming Language | Time Complexity | Space Complexity |
|---|---|---|
| Python | O(1) | O(1) |
| C | O(1) | O(1) |
| Java | O(1) | O(1) |

**Explanation:**

- Time Complexity – O(1): The program performs a fixed number of operations.
- Space Complexity – O(1): The program uses a constant amount of memory.

# 11. Unit Test Cases

| Test Case | Soil Moisture | Expected Output |
|---|---:|---|
| TC01 | 20% | Irrigation Required |
| TC02 | 50% | Irrigation Not Required |
| TC03 | 30% | Irrigation Not Required |
| TC04 | 0% | Irrigation Required |
| TC05 | 100% | Irrigation Not Required |
| TC06 | -10% | Invalid moisture value |
| TC07 | 110% | Invalid moisture value |

# 12. Manual Coding vs AI-Assisted Coding

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code Generation | Written manually | Generated using AI |
| Development Time | Takes more time | Saves time |
| Debugging | Programmer identifies errors | AI helps identify errors |
| Code Optimisation | Requires manual effort | AI suggests improvements |
| Learning | Improves programming skills | Helps understand coding concepts |
| Accuracy | Depends on programmer | Depends on prompt and AI output |
| Testing | Written manually | AI can generate test cases |

# 13. Code Quality Analysis

| Quality Factor | Python | C | Java |
|---|---|---|---|
| Readability | High | Medium | High |
| Code Simplicity | High | Medium | Medium |
| Error Handling | Good | Basic | Good |
| Maintainability | High | Medium | High |
| Execution Speed | Good | High | Good |

Code quality is evaluated based on correctness, readability, maintainability, error handling, reusability and testing support.

## 14. Result

Thus, Python, C and Java programs for the Smart Irrigation System were generated using ChatGPT, Google Gemini and Claude AI with the Persona Prompting Technique. The generated programs were examined, bugs were identified, code was optimised, time and space complexity were analysed, and unit test cases were prepared.

Finally, manual coding and AI-assisted coding were compared. The experiment demonstrated that multiple AI tools help programmers in code generation, debugging, optimisation and software development.
