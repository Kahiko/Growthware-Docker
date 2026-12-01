# Information
    So the goal is to build the code and db images for use in the growthware container to faciliate development.
    A basic knowledge of VS Code and Docker is assumed and not all steps are explicitly listed for any given part but should be close enough for a developer to get things up and running.

## Prerequisite
    1. Docker Desktop:     https://www.docker.com/products/docker-desktop/
    2. VS Code:            https://code.visualstudio.com/download

    The following extensions will be helpful to install in the docker container as well as local:
        1. "Docker" - ms-azuretools.vscode-docker
        2. "Docker Extention Pack" - formulahendry
        3. "C#" - ms-dotnettools.csharp
        4. "C# Dev Kit" - ms-dotnettools.csdevkit
        5. ".NET Watch Attach (Extended)" - vhorinek.dotnetwatchattach-ext
        6. ".NET Install Tool" - ms-dotnettools.vscode-dotnet-runtime
        7. "SQL Server (mssql)" - ms-mssql.mssql

## Files that can be usefull in the "build" process:
    1. pull_Images.cmd - Pull the two images used to create the net_core container
    2. build_NoCache_N_Start.cmd - Will build and start the net_core container without using cache
    3. build_N_Start.cmd - Will build and start the net_core container using cache

# Connect to the growthware-code container
    Docker Desktop must be running and the growthware container must be started first!
        1. Start VS Code - from a command line: code .
        2. Press F1 and select "Dev Containers: Attach to Running Container..."
        3. Select "/growthware-code"
            Note: When this completes you are now connected to the Container

# Get the environment working
    1. Start the "Docker Desktop"
    2. Open a command prompt (local) and change to the directory you have cloned the Growthware-Docker repository to
    3. Run the Growthware-Docker\pull_Images.cmd file to get the base images
    4. Run the Growthware-Docker\build_NoCache_N_Start.cmd to build the images/container, this does the following:
        Utilizes the docker-compose.yml file to do the following:
            1. Build the growthware-code image
            2. Build the growthware-db image
            3. Create growthware-db-volume
        Utilizes the code\Dockerfile to do the following:
            1. Installs GIT
            2. Installs NodeJs
            3. Installs Angular
            4. Clones the growthware repository
            5. Setup the dev certs
            6. Restores and builds the dotnet projects
            7. Installs required Angular packages

## Start working with the container
### Prerequisites
    1. Ensure the Docker Desktop has been started
    2. Ensure that the "growthware" container has been started
    3. Connect to the growthware-code container see: "# Connect to the growthware-code container"

NOTE: There is a compatibility issue with the package-lock.json file in the ubuntu environment.  For now you should delete the package-lock.json file as well as run the command "ng completion":

    4. Open a terminal
    5. Change to folder - cd "/growthware/Net_Core/Web.Angular/"
    6. Delete the the package-lock.json file: rm package-lock.json
    7. Run the command "ng completion" (without the quotes):

## Create the database
### Prerequisites
    1. Ensure the Docker Desktop has been started
    2. Ensure that the "growthware" container has been started
    3. Connect to the growthware-code container see: "# Connect to the growthware-code container"

The first time you build the DB you will need to edit the GrowthWare.json and change two entries.

    1. Open the growthware/Net_Core/GrowthWare.json file
    2. Change the Development_DAL_SQLServer_ConnectionString entry to:
        server=growthware-db;User Id=sa;Password=P@ssw0rd;TrustServerCertificate=true;database=GrowthWare;connection lifetime=5;enlist=true;min pool size=1;max pool size=50
    3. Change the Development_Log_Path entry to:
        /growthware/Net_Core/Web.Api/Logs/

Now that you have updated the GrowthWare.json file you can now create and populate the DB using VS Code.  The following steps create and populate the DB:

    1. From the "Run and Debug" tab. (CTRL + SHIFT + D)
    2. Select "Database Manager" from the drop down
    3. Click "Start Debugging" or press F5

You will need to update the following two functions (use the application) for the ubuntu environment:

        1. Change the "Manage Cachedependency" function's "Directory" on the "Directory Information" tab to CacheDependency/
        2. Change the "Manage Logs" function's "Directory" on the "Directory Information" tab to Logs/

# Connection information for using SSMS with the growthware-db container:
        Server type:    Database Engine
        Server name:    localhost,11433
        Authentication: SQL Server Authentication
        Login:          sa
        Password:       P@ssw0rd