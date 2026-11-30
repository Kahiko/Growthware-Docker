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
    1. Start VS Code - from a command line: code .
    2. Press F1 and select "Dev Containers: Attach to Running Container..."
    3. Select "/growthware-code"
        Note: When this completes you are now connected to the Container

# Get the environment working

    1. Start the "Docker Desktop"
    2. Open a command prompt (local) and change to the directory you have cloned the Growthware-Docker repository to
    3. Get the base images by executing Growthware-Docker\pull_Images.cmd
    4. Execute Growthware-Docker\build_NoCache_N_Start.cmd to build the images/container:
        docker-compose.yml:
            1. Build the growthware-code image
            2. Build the growthware-db image
            3. Create growthware-db-volume
                code\Dockerfile.:
                    1. Install GIT
                    2. Install NodeJs
                    3. Install Angular
                    4. Clone the growthware repository
                    5. Setup the dev certs
                    6. Restore and build
                    7. Install required packages

## Start working with the container
    1. Ensure the Docker Desktop has been started
    2. Connect to the growthware-code container see: "# Connect to the growthware-code container"

NOTE: There is a compatibility issue with the in the package.lock.json file in the ubuntu environment.  For now you should delete the package-lock.json file.

After you have connected to the container for the first time you will need to connect to then container and run the command "ng completion":

    3. Open a terminal
    4. Change to folder - cd "/growthware/Net_Core/Web.Angular/"
    5. Delete the the package-lock.json file: rm package-lock.json
    6. Run the command "ng completion" (without the quotes):

## Create the database

The first time you build the DB you will need to edit the GrowthWare.json changes to find the file use your explorer "open folder" choose ".." then "growthware/Net_Core.  Change these entries:
        DAL_SQLServer_ConnectionString
                Example:
                        "server=growthware-db;User Id=sa;Password=P@ssw0rd;TrustServerCertificate=true;database=GrowthWare;connection lifetime=5;enlist=true;min pool size=1;max pool size=50",
        Log_Path
                Example:
                        "/growthware/Net_Core/Web.Api/Logs/"

Now that you have updated the GrowthWare.json connect to the container with VS Code using the steps outlined in the "Connect to the growthware-code container" section

The following steps create and populate the DB:

    1. Start VS Code (if you haven't already)
    2. From the "Run and Debug" tab. (CTRL + SHIFT + D)
    3. Select "Database Manager" from the drop down
    4. Click start or press F5

You will need to update the following two functions (use the application) for the ubuntu environment:

        1. "Manage Cachedependency" function's "Directory" on the "Directory Information" tab to CacheDependency/
        2. "Manage Logs" function's "Directory" on the "Directory Information" tab to Logs/

# How to connect to the database in the container using SSMS:
        Server type:    Database Engine
        Server name:    localhost,11433
        Authentication: SQL Server Authentication
        Login:          sa
        Password:       P@ssw0rd