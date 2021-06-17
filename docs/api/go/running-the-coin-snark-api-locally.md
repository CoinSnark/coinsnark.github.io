# Running the CoinSnark API Locally

To run the CoinSnark API locally on your machine, follow these simple steps:

1.  **Clone the Repository:** Clone the CoinSnark API repository to your local machine using Git:

    ```
    git clone https://github.com/rmottanet/coinsnark-api-go
    ```
2.  **Navigate to the Project Directory:** Enter the project directory by running the following command:

    ```
    cd coin-snark-api-go
    ```
3.  **Install Dependencies:** Ensure that you have Go installed on your machine. You can download and install it from the [official Go website](https://golang.org/).

    The CoinSnark API uses Gorilla Mux for routing, Godotenv for environment variables, and Cors for Cross-Origin Resource Sharing (CORS) support. You can manage dependencies using the `go.mod` file. Run the following command to ensure that all dependencies are installed:

    ```
    go mod tidy
    ```
4. **Set Up API Keys:** Certain functionalities of the CoinSnark API may require API keys from third-party services. Ensure that you have obtained the necessary API keys and set them up in your environment or configuration files.
   * **Configuring API Keys:** The CoinSnark API provides a `.env.example` file in the root directory as a reference for configuring API keys. Duplicate the `.env.ex` file and rename the duplicate to `.env`. Open the `.env` file in a text editor and add your API keys for third-party services as environment variables. Save the changes made to the `.env` file.
5.  **Run the API Server:** Once you have installed the dependencies and set up the API keys, you can start the API server by running the following command:

    ```
    go run api/cmd/main.go
    ```
6. **Access the API Endpoints:** The CoinSnark API should now be running locally on your machine. You can access the API endpoints using tools like cURL or by making HTTP requests from your preferred programming language or client.
   *   To retrieve the list of supported currencies:

       ```
       curl "http://localhost:8000/api/currency"
       ```
   *   To convert currency:

       ```
       curl "http://localhost:8000/api/convert?from=usd&to=brl&amount=42.75"
       ```

That's it! You now have the CoinSnark API up and running locally on your machine. If you encounter any issues or have any questions, please refer to the documentation or feel free to reach out for assistance.

