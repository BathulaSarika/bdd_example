# Bank Account Withdrawal BDD Example

A small Python example using [Behave](https://behave.readthedocs.io/) to test bank account withdrawals with Gherkin scenarios.

## Setup

Create and activate a virtual environment, then install Behave:

```bash
python3 -m venv venv
source venv/bin/activate
pip install behave
```

## Run the scenarios

From the project directory, run:

```bash
behave
```

The scenarios cover a successful withdrawal and a withdrawal rejected for insufficient funds.
