# Inventory System - Static Code Analysis Lab

## Objective
This lab focuses on improving Python code quality, security, and style using **Pylint**, **Flake8**, and **Bandit**.  
The provided script (`inventory_system.py`) was analyzed, issues were identified, and the most significant ones were fixed.

---

## Tools Used
- **Pylint** — checks for code quality and logical errors.
- **Flake8** — enforces PEP 8 style standards.
- **Bandit** — scans for security vulnerabilities.

---

## 🧾 Issue Table (Before and After Fixes)

| **Issue Type** | **Tool** | **Line(s)** | **Description** | **Fix Approach** |
|----------------|-----------|-------------|------------------|------------------|
| Dangerous default value `logs=[]` | Pylint | 8 | Mutable default shared across calls | Changed to `logs=None` and initialized inside function |
| Bare `except:` usage | Bandit / Pylint | 19 | Hides all exceptions and risks ignoring real errors | Replaced with `except KeyError:` |
| Use of `eval()` | Bandit | 59 | Insecure function execution (CWE-78) | Removed the `eval()` line entirely |
| Missing `with open()` | Pylint | 26, 32 | File not safely closed and missing encoding | Used `with open(file, "r"/"w", encoding="utf-8")` |
| Naming convention violations | Flake8 / Pylint | Multiple | Functions not in `snake_case` | Renamed functions (e.g., `addItem` → `add_item`) |

---

##  Reflection

### 1. Which issues were easiest to fix, and which were hardest?
- **Easiest:** Changing naming conventions and fixing `except:` statements.
- **Hardest:** Understanding why mutable defaults (`logs=[]`) are problematic and replacing them correctly.

### 2. Did the static analysis tools report any false positives?
- Minor style warnings (e.g., blank lines) were not actual bugs but readability suggestions — not critical for functionality.

### 3. How would you integrate static analysis tools into a workflow?
- Integrate Pylint, Flake8, and Bandit into a **pre-commit hook** or **CI pipeline** so code is checked automatically before merging.

### 4. What improvements were observed after fixes?
- Code became more **secure** (no `eval`), **stable** (no silent exceptions), and **readable** (consistent naming and docstrings).

---

##  Deliverables Submitted
1. **Cleaned `inventory_system.py`** (with 5 fixes)
2. **Documentation and reflection in this `README.md`**

---

**Author:** _Your Name_  
**Lab:** Static Code Analysis (Lab 5)  
**Duration:** 90 minutes
