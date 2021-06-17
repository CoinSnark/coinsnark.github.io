# Running the CoinSnark API Locally

To run the CoinSnark API locally on your machine, follow these simple steps:

1.  Clone the CoinSnark application repository from GitHub to your local environment. You can do this by executing the following command in the terminal:

    ```
    git clone https://github.com/rmottanet/coinsnark-api-fk
    ```
2.  Navigate to the `coinsnark-api-fk` directory within the cloned repository:

    ```
    cd coinsnark-api-fk
    ```
3.  Ensure you have all dependencies installed by running the command:

    ```
    pip install -r requirements.txt
    ```
4.  After installing the dependencies, navigate to the `coinsnark` directory within the cloned repository:

    ```
    cd coinsnark
    ```
5.  Execute the following command to start the Flask server:

    ```
    flask run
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

That's it! Now you have the CoinSnark API up and running locally on your machine. If you encounter any issues or have any questions, please refer to the documentation or feel free to reach out for assistance.
