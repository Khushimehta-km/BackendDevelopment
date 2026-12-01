# Python Testing Using Pytest and GitHub Actions

## 1. Project Overview

This project demonstrates automated testing of Python applications using **Pytest** and **GitHub Actions**.

Pytest is used to write and execute test cases, while GitHub Actions automatically runs the tests whenever code is pushed to GitHub or a Pull Request is created.

## 2. Objectives

- To understand automated testing using Pytest.
- To write and execute Python test cases.
- To configure GitHub Actions for Continuous Integration (CI).
- To automatically execute tests whenever code is pushed to GitHub.
- To identify errors through automated test reports.

## 3. Technologies Used

- Python
- Pytest
- Git and GitHub
- GitHub Actions
- YAML

## 4. Project Structure

```text
LEC-44,45/
│
├── app.py
├── test_app.py
├── requirements.txt
├── README.md
│
└── .github/
    └── workflows/
        └── pytest.yml
```

## 5. Installation

Install Pytest using:

```bash
pip install pytest
```

Install project dependencies:

```bash
pip install -r requirements.txt
```

## 6. Application Code

The `app.py` file contains a simple addition function.

```python
def add(a, b):
    return a + b
```

## 7. Test Cases

The `test_app.py` file contains test cases to verify the addition function.

```python
from app import add

def test_add():
    assert add(2, 3) == 5

def test_add_negative():
    assert add(-2, -3) == -5
```

## 8. Execute Tests Locally

Run the following command:

```bash
python -m pytest -v
```

### Expected Output

```text
test_app.py::test_add PASSED
test_app.py::test_add_negative PASSED

2 passed
```

## 9. GitHub Actions Configuration

The workflow file is located at:

`.github/workflows/pytest.yml`

GitHub Actions performs the following steps:

1. Checkout the repository.
2. Set up Python.
3. Install project dependencies.
4. Execute Pytest test cases.
5. Display the test results.

The workflow runs automatically on:
- Push to the main branch.
- Pull Requests targeting the main branch.

## 10. Continuous Integration (CI)

Continuous Integration is a development practice in which code changes are automatically tested whenever developers push their code to a shared repository.

GitHub Actions helps automate this process and provides test results.

## 11. Result

Successfully implemented automated Python testing using Pytest and GitHub Actions.

Both test cases executed successfully, demonstrating the working of automated testing and Continuous Integration.

## 12. Conclusion

This project demonstrates how Pytest can be used for automated testing and how GitHub Actions can automate the testing process. It helps improve code reliability and makes software development more efficient.
