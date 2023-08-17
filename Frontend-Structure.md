Our Frontend is an AngularJS single-page application. It consists of multiple components, including user authentication, [Journey](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Journey-Objects) creation and browsing, admin tools for individual [Datafiles](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Datafile-Objects), and upload of different data types and datasets. Our Frontend allows for using our [Backend](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend-Structure) in an easy-to-use and user-friendly way and can be treated as a proposition for further development. It also offers different visualizations for the queried result requested from the Backend.

### Structure

All of the code is situated within the `frontend/src` folder.

- `app` includes the base application and different components, as well as routing logic
- `assets` includes external data and the i18n translation files
- `environments` contains config files for the different deployments
- `utils` contains different minor support functionalities

### Frontend Modules
The `frontend/src/app` folder contains different Angular modules. Each module contains the business logic for a certain part of the application and can be lazily loaded. Each module contains a declaration of required (i.e., imported) modules and the contained components. Optionally, it also defines routes to the different components. By default, the frontend consists of ten different modules:
- `app` contains a core base component and further minor components, such as tables and the filter component
- `auth` contains functionalities for user authorization and authentication
- `journeys` contains all components required to explore data and create journeys
- `map` contains the map component 
- `shared` contains miscellaneous components, which are reused in different places of the application
- `material` and `primeNG` gather their respective UI-components