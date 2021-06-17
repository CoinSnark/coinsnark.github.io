# Running Tests

The CoinSnark API has a test suite to ensure code integrity and quality. To run tests locally or in a continuous integration environment, follow these simple steps:

1.  **Running Tests Locally:** To run tests locally, navigate to the root directory of the project and execute the following command:

    ```
    go test ./...
    ```

    This command will run all tests in the current directory and all its subdirectories.
2.  **GitHub Actions:** The CoinSnark API is configured to use GitHub Actions for continuous integration. Tests are automatically run on every push or pull request in the repository.

    The configuration to run tests in GitHub Actions is defined in the `.github/workflows/test.yml` configuration file. This file contains the necessary steps to set up the environment and run automated tests. If necessary, you can customize or expand these steps to meet the specific needs of your project.

    By using GitHub Actions for test execution, you ensure that code is automatically tested with each change, helping to identify issues quickly and maintain code quality over time.

***

I hope this text provides a clear understanding of how to run tests locally and how they are configured and executed in GitHub Actions for continuous integration. If you need further information or assistance, feel free to reach out!
