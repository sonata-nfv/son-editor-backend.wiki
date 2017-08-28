Even though the editor components can be deployed on separated hosts, the default way to install and run it is as a self-contained Docker container to simplify its distribution and deployment. The following figure shows this scenario in which backend and frontend are executed in a single container which can be accessed by users using their default browser.

![Editor deployment](img/D33_son_editor_deployment2.png)

## Installation

The editor (frontend and backend) can be installed and deployed as single Docker container and a docker-compose script.

1. Since the editor uses OAuth to authenticate its users, a OAuth application token is required to run it. To retrieve such a token (from GitHub), go to [GitHub Settings > OAuth applications](https://github.com/settings/developers) and 'Register a new application'.
    * Chose an application name: `SONATA Editor`
    * Configure the URL of your installation: `http://localhost/` or `http://your-domain.com`
    * Configure the authentication callback URL: `http://localhost/backend/login` or `http://your-domain.com/backend/login`
    * `Save` and collect the generated `ClientID` and `ClientSecretnt` for step 4
2. Clone this repository:
    * `git clone https://github.com/sonata-nfv/son-editor-backend`
3. Switch to `son-editor-backend` folder:
    * `cd son-editor-backend/`
4. Add GitHub OAuth `ClientID` and `ClientSecret` to `config.yaml`
    * `vim config.yaml`
5. Build and run container:
    * `docker-compose up`

Open your web browser and point to your server / local machine, e.g., `http://localhost/` and login to the editor using your GitHub account.

## Development

### Python environment
We recommend using [venv](https://docs.python.org/dev/tutorial/venv.html). If you have setup your Python 3 environment, open a shell in your virtual environment
and install [son-cli:v2](https://github.com/sonata-nfv/son-cli/tree/v2.0).

* `pip install git+https://github.com/sonata-nfv/son-cli.git`
* `python setup.py install`
* `python setup.py develop`

To re-build the container:

* Do `docker-compose build --no-cache`

### Testing

* Configuration file used during tests: `src/son_editor/config.yaml`
* Run tests: `python setup.py test`