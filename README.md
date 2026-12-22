# OrangeHRM

A UI test for the [OrangeHRM demo site](https://opensource-demo.orangehrmlive.com/), written in Python with Selenium, pytest and the Page Object Model.

The test logs in with the public demo account, opens the Admin page, starts adding a user, picks a role and types an employee name.

## Setup

You need Python 3.10 or later and Chrome or Firefox. Selenium downloads the matching driver itself.

```sh
git clone https://github.com/awais-manzoor110/OrangeHRM.git
cd OrangeHRM
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the environment with `.venv\Scripts\activate`.

## Run

```sh
pytest tests
pytest tests --browser_name firefox
```
