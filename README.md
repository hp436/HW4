
##  Features

•⁠  ⁠REPL (Read-Eval-Print Loop) interface for continuous user interaction.  
•⁠  ⁠Arithmetic operations: Addition, Subtraction, Multiplication, Division.  
•⁠  ⁠Special commands:  
  - ⁠ help ⁠ → Show available commands.  
  - ⁠ history ⁠ → Show session calculation history.  
  - ⁠ exit ⁠ → Quit application.  
•⁠  ⁠Input validation & error handling (both LBYL & EAFP approaches).  
•⁠  ⁠Calculation management with history and factory design pattern.  
•⁠  ⁠100% test coverage with ⁠ pytest ⁠ and ⁠ pytest-cov ⁠.  
•⁠  ⁠CI/CD pipeline using GitHub Actions enforcing coverage.  

---


##  Setup Instructions

### 1. Clone Repository

⁠ bash
git clone https://github.com/<your-username>/calculator-cli.git
 ⁠

### 2. Create Virtual Environment

⁠ bash
python -m venv venv
source venv/bin/activate   
venv\Scripts\activate      
 ⁠

### 3. Install Dependencies

⁠ bash
pip install -r requirements.txt
 

pytest
pytest-cov


---

## Usage

Start the calculator REPL:

⁠ bash
python -m app.calculator



---

##  Testing

Run all tests with coverage:

⁠ bash
pytest --cov=app tests/
 ⁠

Generate coverage report:

⁠ bash
coverage report
 ⁠

Enforce 100% coverage (CI will fail otherwise):

⁠ bash
coverage report --fail-under=100
 ⁠

If you intentionally exclude lines (e.g., ⁠ pass ⁠, ⁠ continue ⁠), use:

⁠ python
pass  # pragma: no cover
 ⁠

---

##  GitHub Actions CI/CD

The project uses GitHub Actions to automatically:  

1.⁠ ⁠Install dependencies.  
2.⁠ ⁠Run unit tests with coverage.  
3.⁠ ⁠Enforce 100% coverage.  

Workflow file: ⁠ .github/workflows/python-app.yml ⁠

⁠ yaml
name: Python application

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.x
      uses: actions/setup-python@v2
      with:
        python-version: '3.x'
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install pytest pytest-cov
    - name: Run tests with coverage
      run: |
        pytest --cov=app tests/
    - name: Check coverage
      run: |
        coverage report --fail-under=100
 ⁠

---