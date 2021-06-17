# Architecture

The CoinSnark application follows the MVC (Model-View-Controller) architecture, providing JSON responses and being accessed by a frontend hosted in a GitHub repository, specifically on a GitHub Page.

### Design Principles:

* **Modularity:** The application is modular, simplifying maintenance and scalability. Each component (Model, Controller) is independent, allowing for easy addition and modification of functionalities.
* **Separation of Concerns:** Each component has a clear responsibility. Models represent domain entities and encapsulate data for API responses, while controllers manage the flow of HTTP requests, interpret requests, invoke appropriate services, and format JSON responses.
* **Code Organization in Files:** The different components of the application are organized into separate files, improving readability and facilitating code maintenance.
* **Access to External APIs:** The application accesses different external APIs to obtain data about exchange rates and supported currencies.
* **Use of Memory Cache:** It utilizes the language's native memory cache to store data obtained from external APIs, reducing response time and load on external API servers.
* **Scalability:** The project is prepared to scale easily, including the potential integration of an in-memory database, such as Redis, to increase data storage and retrieval capacity.

### MVC Architecture:

#### Controllers:

Controllers in the `controllers` folder manage the flow of HTTP requests, acting as intermediaries between API routes and business logic. They interpret requests, invoke appropriate services to perform necessary operations, and format JSON responses.

#### Services:

Services in the `services` folder contains the main business logic of the application. They encapsulate specific operations related to currency conversion, such as calculations and data manipulation, being invoked by controllers to perform business operations.

#### Integrations:

Integrations in the `integrations` folder is responsible for interacting with external APIs. They encapsulate the necessary logic to obtain data from different external sources, such as exchange rate APIs and information about supported currencies.

#### Middleware:

Middlewares in the `middleware` folder provides a mechanism for executing common logic on all HTTP requests before reaching the controllers. They are responsible for input validation and ensuring the integrity of received data, ensuring that only valid requests are processed by the controllers.

#### Models:

Models in the `models` folder defines the data structure of the application, representing domain entities. They encapsulate the data required for API responses.

This modular and well-defined structure facilitates code maintenance, extension, and understanding throughout the project's lifecycle.
