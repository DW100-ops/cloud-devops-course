# Day 2 Assignment: CI/CD Pipeline Annotation

## Task 1: Explain the YAML

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - name: Run unit tests
        run: python -m unittest -v

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build message
        run: echo "Application build successful"
```

- **`name`**: Sets the display name of the workflow (`CI`) in the GitHub Actions tab so it is easy to identify.
- **`on`**: Defines the trigger events that automatically start the pipeline—specifically when code is pushed to `main`, when a Pull Request is opened or updated, or when triggered manually via `workflow_dispatch`.
- **`jobs`**: Groups together all the individual tasks (`test` and `build`) that the workflow will execute.
- **`runs-on`**: Specifies the type of virtual machine runner (`ubuntu-latest`) GitHub spins up to execute the job.
- **`uses: actions/checkout`**: Runs an official pre-built GitHub Action that downloads a copy of the repository's code onto the virtual machine so the tests can access `app.py` and `test_app.py`.
- **`run`**: Executes a shell command directly on the Ubuntu runner—in this case, running Python's `unittest` framework in verbose mode (`-v`) to verify all unit tests.

---

## Task 2: Draw the CI Pipeline

```text
[1. Trigger] ──▶ [2. Runner] ──▶ [3. Checkout] ──▶ [4. Python Setup] ──▶ [5. Test Execution] ──▶ [6. Final Result]
```

1. **Trigger:** A developer pushes code to `main`, opens/updates a Pull Request, or clicks "Run workflow" manually.
2. **Runner:** GitHub Actions provisions a fresh, isolated Ubuntu Linux virtual machine (`ubuntu-latest`).
3. **Checkout:** The `actions/checkout@v5` step clones the repository files onto the runner's workspace.
4. **Python setup:** The `actions/setup-python@v6` step installs and configures Python 3.12 on the runner.
5. **Test execution:** The runner executes `python -m unittest -v`, automatically discovering `test_app.py` and running all unit test methods.
6. **Final result:** If all assertions pass, the `test` job turns green, triggers the dependent `build` job, and marks the pipeline as successful (or fails with a red X and blocks merging if any test fails).

---

## Task 3: Cloud CI/CD Comparison

| Purpose                    | AWS          | Azure                    | Google Cloud                        |
| :------------------------- | :----------- | :----------------------- | :---------------------------------- |
| **Pipeline orchestration** | CodePipeline | Azure Pipelines          | Cloud Build triggers / Cloud Deploy |
| **Build and test**         | CodeBuild    | Azure Pipelines agents   | Cloud Build                         |
| **Deployment**             | CodeDeploy   | Pipelines release stages | Cloud Deploy                        |

---

## Task 4: Scenario-Based Question

The hospital should implement **Continuous Delivery** rather than Continuous Deployment. Because a hospital scheduling system is high-risk and directly affects patient care and clinical operations, automated deployments without human oversight could disrupt critical services if an edge-case issue slips past automated tests. Continuous Delivery ensures every update passes automated testing and is always ready for production while requiring a manual approval gate before releasing to live hospital systems.

---

## Task 5: Reflection

- **What caused your CI pipeline to fail?** Changing the `add(a, b)` function in `app.py` from addition (`a + b`) to subtraction (`a - b`) on the `break-it` branch caused `test_add` to fail.
- **How did you identify the error?** I opened the failed check in the Pull Request's **Checks** tab, expanded the `Run unit tests` step inside the `test` job, and read the traceback showing `AssertionError: -1 != 5`.
- **How did you fix it?** I edited `app.py` on the `break-it` branch to restore `return a + b` and pushed the commit, which automatically re-triggered the workflow and passed all tests.
- **Why should a developer never merge code with failing tests?** Merging failing code introduces known bugs directly into the shared `main` branch, breaking the application for other team members and risking broken releases reaching production users.
