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

To write and implement Python, C and Java programs using multiple AI tools with the Persona Prompting Technique. To identify bugs, optimise code, analyse complexity, generate unit tests and compare manual coding with AI-assisted coding.

## 2. Objective

- To understand AI-assisted programming.
- To generate programs using multiple AI tools.
- To identify and debug errors in AI-generated code.
- To optimise code for better performance.
- To analyse time and space complexity.
- To generate unit test cases.
- To compare manual coding and AI-assisted coding.

## 3. Application Selected

**Smart Irrigation System**

A Smart Irrigation System is an application that determines whether plants require watering based on soil moisture, temperature and weather conditions.

## 4. AI Tools Used

1. ChatGPT
2. Google Gemini
3. Claude AI

## 5. Persona-Based Prompting

### Prompt 1 – Python Code Generation (ChatGPT)

```text
Act as an experienced Python programmer.

Develop a Python program for a Smart Irrigation System.

Requirements:
1. Get soil moisture percentage as input.
2. Get temperature as input.
3. Get weather condition as input.
4. If soil moisture is below 30%, irrigation is required.
5. If soil moisture is 30% or above, irrigation is not required.
6. Display the irrigation decision.

Write clean and simple Python code.
```

### Prompt 2 – C Code Generation (Google Gemini)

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

Use conditional statements.
Write simple and readable C code.
```

### Prompt 3 – Java Code Generation (Claude AI)

```text
Act as an experienced Java developer.

Create a Java program for a Smart Irrigation System.

Requirements:
1. Read soil moisture percentage.
2. Read temperature.
3. Read weather condition.
4. Check whether soil moisture is below 30%.
5. Display whether irrigation is required.

Use Scanner class and conditional statements.
Write clean and understandable Java code.
```

## 6. Generated Programs

### A. Python Program

```python
def smart_irrigation():
    moisture = float(input("Enter soil moisture (%): "))
    temperature = float(input("Enter temperature (°C): "))
    weather = input("Enter weather condition: ")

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
Enter soil moisture (%): 20
Enter temperature (°C): 38
Enter weather condition: Sunny
Irrigation Required
```

### B. C Program

```c
#include <stdio.h>

int main() {
    float moisture, temperature;
    char weather[20];

    printf("Enter soil moisture: ");
    scanf("%f", &moisture);

    printf("Enter temperature: ");
    scanf("%f", &temperature);

    printf("Enter weather condition: ");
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
Enter weather condition: Sunny
Irrigation Required
```

### C. Java Program

```java
import java.util.Scanner;

public class SmartIrrigation {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter soil moisture: ");
        double moisture = sc.nextDouble();

        System.out.print("Enter temperature: ");
        double temperature = sc.nextDouble();

        System.out.print("Enter weather condition: ");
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
Enter weather condition: Sunny
Irrigation Required
```

## 7. Bug Identification

| Bug / Issue | Description | Solution |
|---|---|---|
| Invalid moisture | Moisture value may exceed 100 or be negative | Add input validation |
| Incorrect input | User may enter invalid data | Add exception handling |
| Unused variables | Temperature and weather are collected but not used | Extend the decision logic |
| Boundary condition | Moisture exactly 30% | Check the condition carefully |

## 8. Code Optimisation

The following improvements can be made:

1. Use meaningful variable names.
2. Remove unnecessary statements.
3. Add input validation.
4. Use functions for reusable code.
5. Improve readability and maintainability.

### Optimised Python Code

```python
def check_irrigation(moisture):
    if not 0 <= moisture <= 100:
        return "Invalid moisture value"

    return "Irrigation Required" if moisture < 30 else "Irrigation Not Required"

moisture = float(input("Enter soil moisture: "))
print(check_irrigation(moisture))
```

## 9. Time and Space Complexity Analysis

| Programming Language | Time Complexity | Space Complexity |
|---|---|---|
| Python | O(1) | O(1) |
| C | O(1) | O(1) |
| Java | O(1) | O(1) |

**Explanation:**

- Time Complexity – O(1): The program performs a fixed number of operations.
- Space Complexity – O(1): The program uses a constant amount of memory.

## 10. Unit Test Cases

| Test Case | Soil Moisture | Expected Output |
|---|---:|---|
| TC01 | 20% | Irrigation Required |
| TC02 | 50% | Irrigation Not Required |
| TC03 | 30% | Irrigation Not Required |
| TC04 | 0% | Irrigation Required |
| TC05 | 100% | Irrigation Not Required |
| TC06 | -10% | Invalid moisture value |
| TC07 | 110% | Invalid moisture value |

## 11. Manual Coding vs AI-Assisted Coding

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code Generation | Written manually | Generated using AI |
| Development Time | Takes more time | Saves time |
| Debugging | Programmer identifies errors | AI helps identify errors |
| Code Optimisation | Requires manual effort | AI suggests improvements |
| Learning | Improves programming skills | Helps understand coding concepts |
| Accuracy | Depends on programmer | Depends on prompt and AI output |
| Testing | Written manually | AI can generate test cases |

## 12. Code Quality Analysis

| Quality Factor | Python | C | Java |
|---|---|---|---|
| Readability | High | Medium | High |
| Code Simplicity | High | Medium | Medium |
| Error Handling | Good | Basic | Good |
| Maintainability | High | Medium | High |
| Execution Speed | Good | High | Good |

## 13. Result

Thus, Python, C and Java programs for the Smart Irrigation System were generated using multiple AI tools with the Persona Prompting Technique. Bugs were identified, code was optimised, time and space complexity were analysed, and unit test cases were prepared.

Finally, manual coding and AI-assisted coding were compared. The experiment demonstrated that AI tools help reduce development time and support code generation, debugging, optimisation and testing.

The corresponding Prompt is executed successfully.
