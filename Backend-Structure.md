Our Backend is built with a dockerized, RESTful layered (model, service, and controller), microservices architecture in mind, thus more microservices can be added easily by deploying further Docker containers. Our Backend by default consists of the main Public API container (ExpressJS), MongoDB container, and the Python Microservice container. The Public API container is the only one accessible publically, thus should be called by the Frontend. Finally, our BE supports user authentication and extensive documentation.

The descriptions of the BE end-points are accessible at `localhost:40000/docs` after deploying the project (Swagger docs), and the descriptions and examples for all JSON objects used by the BE can be found in [here](https://github.com/Corgam/SS23_ADSP_TCF/wiki).

### Structure

All of the code is situated within the `backend` folder. Additionally, the backend uses TypeScript interfaces specified in the `common/types` folder.

- `public-api` contains all code for the main public API
  - `src` main source folder
    - `config` contains all config variables used by the public API code
    - `controllers` includes all routes logic and routing code
    - `errors` contains a declaration of custom errors, used by the error middleware
    - `middlewares` contains all middleware layers used by the express server
    - `models` contains schemas for the databases
    - `services` contains the algorithms that fulfill the business requirements
  - `__test__` includes all unit tests for public API
- `data-science` contains all code for the Python microservice
  - `app`
    - `controllers` includes all routes logic and routing code
    - `services` contains the algorithms that fulfill the business requirements
  - `config` contains all config variables used by the Python microservice code
  - `tests` includes all unit tests for the Python microservice