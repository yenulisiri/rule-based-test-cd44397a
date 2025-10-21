# Rule-Based Python Project

Pure rule-based Python project with comprehensive testing.

## Description
Rule-based testing: [
  {
    "functional_requirements": [
      "The system shall perform addition.",
      "The system shall perform subtraction.",
      "The system shall perform multiplication.",
      "The system shall perform division.",
      "The system shall allow users to input numbers via keyboard.",
      "The system shall allow users to input numbers via on-screen buttons.",
      "The system shall instantly display calculation results.",
      "The system shall provide a clear function to reset inputs.",
      "The system shall support decimal numbers for precision.",
      "The system shall handle errors for invalid operations (e.g., division by zero).",
      "The system shall support keyboard shortcuts for faster interaction."
    ],
    "non_functional_requirements": [
      "Calculations shall be near-instantaneous without lag (Performance).",
      "The user interface shall be simple, visually clear, straightforward, and intuitive (Usability).",
      "The user interface shall be accessible to users of all levels (Usability).",
      "The software shall run efficiently on Windows, macOS, and Linux (Compatibility/Portability).",
      "The software shall not require extensive system resources (Resource Efficiency).",
      "The system shall handle large numbers and operations without unexpected crashes (Reliability).",
      "The system shall prevent unauthorized code execution (Security).",
      "The architecture shall allow for future enhancements (e.g., scientific calculations) without significant redesigns (Scalability).",
      "The software shall be lightweight and portable (Portability)."
    ],
    "constraints": [
      "The initial scope is limited to basic arithmetic operations."
    ],
    "uml_entities": [
      {
        "name": "Calculator",
        "attributes": [
          "currentDisplayValue: String",
          "firstOperand: double",
          "secondOperand: double",
          "currentOperator: String",
          "isNewNumber: boolean"
        ],
        "methods": [
          "processDigit(digit: String): void",
          "processDecimal(): void",
          "processOperator(op: String): void",
          "calculate(): double",
          "clear(): void",
          "handleError(message: String): void"
        ]
      },
      {
        "name": "CalculatorUI",
        "attributes": [],
        "methods": [
          "display(value: String): void",
          "onDigitButtonClick(digit: String): void",
          "onOperatorButtonClick(op: String): void",
          "onClearButtonClick(): void",
          "onEqualsButtonClick(): void",
          "showErrorMessage(message: String): void"
        ]
      },
      {
        "name": "KeyboardInputHandler",
        "attributes": [],
        "methods": [
          "handleKeyPress(key: String): void",
          "notifyCalculatorUI(input: String): void"
        ]
      }
    ],
    "relationships": [
      {
        "from": "CalculatorUI",
        "to": "Calculator",
        "type": "association",
        "label": "uses"
      },
      {
        "from": "CalculatorUI",
        "to": "KeyboardInputHandler",
        "type": "association",
        "label": "receives input from"
      },
      {
        "from": "Calculator",
        "to": "CalculatorUI",
        "type": "association",
        "label": "updates display via"
      }
    ],
    "sequence_diagram": {
      "participants": [
        {
          "name": "User",
          "type": "actor"
        },
        {
          "name": "CalculatorUI",
          "type": "boundary"
        },
        {
          "name": "Calculator",
          "type": "control"
        }
      ],
      "messages": [
        {
          "order": 1,
          "from": "User",
          "to": "CalculatorUI",
          "message": "inputDigit(\"2\")"
        },
        {
          "order": 2,
          "from": "CalculatorUI",
          "to": "Calculator",
          "message": "processDigit(\"2\")"
        },
        {
          "order": 3,
          "from": "User",
          "to": "CalculatorUI",
          "message": "inputOperator(\"+\")"
        },
        {
          "order": 4,
          "from": "CalculatorUI",
          "to": "Calculator",
          "message": "processOperator(\"+\")"
        },
        {
          "order": 5,
          "from": "User",
          "to": "CalculatorUI",
          "message": "inputDigit(\"3\")"
        },
        {
          "order": 6,
          "from": "CalculatorUI",
          "to": "Calculator",
          "message": "processDigit(\"3\")"
        },
        {
          "order": 7,
          "from": "User",
          "to": "CalculatorUI",
          "message": "pressEquals()"
        },
        {
          "order": 8,
          "from": "CalculatorUI",
          "to": "Calculator",
          "message": "calculate()"
        },
        {
          "order": 9,
          "from": "Calculator",
          "to": "CalculatorUI",
          "message": "display(result: \"5\")"
        },
        {
          "order": 10,
          "from": "CalculatorUI",
          "to": "User",
          "message": "showResult(\"5\")"
        }
      ]
    },
    "use_case_diagram": {
      "actors": [
        {
          "name": "User",
          "alias": "A1"
        }
      ],
      "system_boundary": {
        "name": "Simple Calculator Software",
        "use_cases": [
          {
            "name": "Perform Calculation",
            "alias": "UC1"
          },
          {
            "name": "Input Number",
            "alias": "UC2"
          },
          {
            "name": "Select Operator",
            "alias": "UC3"
          },
          {
            "name": "Clear Display",
            "alias": "UC4"
          },
          {
            "name": "Handle Invalid Operation",
            "alias": "UC5"
          },
          {
            "name": "Use Keyboard Shortcut",
            "alias": "UC6"
          }
        ]
      },
      "associations": [
        {
          "from": "A1",
          "to": "UC1"
        },
        {
          "from": "A1",
          "to": "UC2"
        },
        {
          "from": "A1",
          "to": "UC3"
        },
        {
          "from": "A1",
          "to": "UC4"
        },
        {
          "from": "A1",
          "to": "UC5"
        },
        {
          "from": "A1",
          "to": "UC6"
        }
      ]
    }
  }
]

## Files
- `main.py`: Main rule-based Python code (your original code)
- `test_main.py`: Unit tests for the rule-based code
- `.github/workflows/python-tests.yml`: GitHub Actions workflow for testing

## Project Structure
This repository contains:
1. Your original rule-based code in `main.py`
2. Unit tests specifically designed to test your rule-based code
3. Automated testing via GitHub Actions

## Running Tests Locally

```bash
# Run unit tests
python -m unittest test_main.py -v

# Run with coverage (if coverage installed)
python -m coverage run -m unittest test_main.py
python -m coverage report
```

## Test Status

![Python Tests](https://github.com/yenulisiri/rule-based-test-cd44397a/actions/workflows/python-tests.yml/badge.svg)

View test results: https://github.com/yenulisiri/rule-based-test-cd44397a/actions

## What This Tests
This project tests your rule-based code against the specified test cases to validate:
- Correctness of business logic
- Proper error handling
- Expected functionality
- Edge cases and boundary conditions
