# LAB03 – Selenium Test Pack (Python + pytest)

This pack contains 6 Selenium test cases for a static `login.html`. It **does not require dashboard.html**;
success is asserted via the message area (`#msg`) that shows **"Login success"**.

## Structure
- `tests/test_login_cases.py` – 6 required cases
- `pytest.ini` – pytest config
- `requirements.txt` – minimal deps

## How to run
1) Install Python 3.10+.
2) Upgrade/install Selenium & pytest:
   ```bash
   pip install -r requirements.txt
   # or: pip install --upgrade selenium pytest
   ```
3) Put **this folder** in the same directory as **your `login.html`**, e.g.
   ```
   C:\lab3\
     ├─ login.html
     └─ lab3-selenium-tests\
         ├─ tests\
         ├─ pytest.ini
         └─ requirements.txt
   ```
4) Run tests from inside this folder:
   ```bash
   cd lab3-selenium-tests
   pytest -q
   ```

## Notes
- Selenium 4.6+ uses **Selenium Manager**, so you usually **don't need to download ChromeDriver** manually.
- If your `login.html` still redirects to `dashboard.html`, tests will **still pass** if the success message is visible briefly.
  If necessary, comment out the redirect line in your HTML:
  ```js
  // setTimeout(()=>{ window.location.href="dashboard.html"; }, 450);
  ```
