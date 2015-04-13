
Read [Installation - Prerequisites](https://github.com/ufal/lindat-repository/wiki/Installation----Prerequisites) before.


The following variables will be used in the following text:

```
export INSTITUTE=our_institute
export DSPACE_INSTANCE_NAME=repository
export DSPACE_SOURCE_DIRECTORY=/opt/repository/$INSTITUTE/sources/dspace
export DSPACE_WORKSPACE=/opt/repository/$INSTITUTE/workspace
export DSPACE_INSTALLATION_DIRECTORY=/opt/repository/$INSTITUTE/installations
```

# Clone lindat-dspace from Git Repository

Clone the current version of DSpace from git repository, use (https://github.com/ufal/lindat-dspace.git) for read-only access.

```
git clone git@github.com:ufal/lindat-dspace.git $DSPACE_SOURCE_DIRECTORY
```
## Populate workspace

To get the directory structure of old lindat-repository

```
cd $DSPACE_SOURCE_DIRECTORY/utilities/project_helpers
./setup.sh $DSPACE_WORKSPACE
```

## Update Configuration

### Update DSpace Configuration

If the variables in `$DSPACE_WORKSPACE/config/template/variable.makefile` are not correct, copy the file to `$DSPACE_WORKSPACE/config/` and update them.

```
cd $DSPACE_WORKSPACE/config/
cp template/variable.makefile .
vim variable.makefile
```

Optionally create start/stop scripts to start/stop your server "stack" (apache, tomcat, postgres...)
review `$DSPACE_WORKSPACE/scripts/start_stack_example.sh` and `$DSPACE_WORKSPACE/scripts/stop_stack_example.sh`. If you don't like what is in there create `$DSPACE_WORKSPACE/scripts/start_stack.sh` and `$DSPACE_WORKSPACE/scripts/stop_stack.sh` of your own. You might want to check another examples in `$DSPCAE_WORKSPACE/scripts/{start,stop}_stack_example.old`

Create a copy of distribution config file inside `$DSPACE_WORKSAPCE/sources/` and name it @local.properties@

```
cp $DSPACE_WORKSPACE/config/local.conf.dist $DSPACE_WORKSAPCE/sources/local.properties
```

Update the `local.properties` file and provide the required values (**list should be updated!**):

| Property Name | Property Value | *Comments |
| ------------- | -------------- | --------- |
| lr.dspace.hostname | The url of your dspace instance. e.g. @ufal-point-dev.ms.mff.cuni.cz@ | DSpace host name - should match base URL.  Do not include protocol i.e. http or https and do not include port, this is only the name of server. Also do not use localhost because using this property some external links will be generated |
|lr.dspace.baseUrl|The base URL of the dspace instance. e.g. @http://ufal-point-dev.ms.mff.cuni.cz:8080/$DSPACE_INSTANCE_NAME@ | DSpace base URL.  the full url of the instance|
|lr.database|Name of the database|The name of the database that you will use for your dspace instance. If the database is not created yet, this name will be used to create the new database. *Be careful with the trailing spaces in the name!* |
|lr.db.username|User name to connect to database|This user should have read/write permissions on your database|
|lr.db.password|Password of the given user|Don't write the password in any other file and don't commit this local.properties file to remote repository|
|lr.utilities.database|Name of the utilities database||
|lr.dspace.dir|The installation directory of your instance||
|lr.solr.log.server|Solr server address that your instance is using e.g. @http://ufal-point-dev.ms.mff.cuni.cz:8080/$DSPACE_INSTANCE_NAME/solr@||
|lr.help.mail|||
|lr.mail.from.address|||
|lr.ga.analytics.key.file |Path to the Google Analytics API key file|Make sure to copy the real API key file to this location upon first installation|
|lr.ga.analytics.account.email|||
|lr.info.recipient|||
|lr.feedback.recipient|||
|lr.errors.email|Email where errors logged from specific loggers will be sent.|If you will not use this feature, update dspace.cfg and set this variable to an empty string.|


*Note:* Please change all the emails to proper unique email addresses for your DSpace instance to avoid any conflicts with other instances.

Also check all remaining variables, see notes below::

|*Property Name*|*Property Value*|*Comments*|
|-------------|--------------|---------|
|ufal.handleserver|local or epic|local uses the local handle server will ignore the pid service settings and epic uses the epic pid service|
|ufal.db.name|Name of the RDBMS|This is not the name of the database you are using. Instead the name of the RDBMS used e.g. postgres or oracle. This is required for database creation scripts.|
|ufal.db.url|Connection URL of the database for postgres use jdbc:postgresql://localhost:5432/${ufal.database}|Make sure you are using the correct port and if you are connecting to remote server, verify that the port is accessible. Do not change the ${ufal.database}, the database name will be substituted from above property. |
|ufal.db.driver|The database driver you are using. For postgres it is org.postgresql.Driver|Make sure that the required jars are available. In our case the jars are part of UFAL Utilities|
|ufal.utilities.db.url|Connection URL of the utilities database use jdbc:postgresql:${ufal.utilities.database}||
|ufal.dspace.version|Version of the dspace instance|You can use this value to append version with other values. Currently we are not using this property|
|ufal.dspace.name|A description of your dspace instance|it will be used as a description of your dspace instance for other services|
|ufal.utilities.dir|${dspace.dir}/utilities|Leave it as it is.|
|ufal.utilities.functionalitymanager.class|cz.cuni.mff.ufal.lindat.utilities.FunctionalityManager|You can provide your own implementation of FunctionalityManager and change the class name here|
|ufal.mail.server|Mail server address|you can use 127.0.0.1, if configured on localhost|
|ufal.solr.log.server|Provide the solr server address that your instance is using.|Make sure to add the entry of your solr application in tomcat server.xml. If the solr server is only accessible through localhost, use the appropriate local host address.|
|ufal.replication.*|Ask EUDAT for the credentials to an IRODS server.|If you will not use this feature, update dspace.cfg and set these variables to empty strings.|
| The rest of the configuration is self explanatory.|

### Update Tomcat Configuration

Add the following configuration in the `/etc/tomcat6/server.xml` file inside the element Host.

```
<Host name="localhost" appBase="webapps" unpackWARs="true" autoDeploy="true" xmlValidation="false" xmlNamespaceAware="false">

        <Context path="/$DSPACE_INSTANCE_NAME/xmlui" docBase="$DSPACE_INSTALLATION_DIRECTORY/webapps/xmlui"
                       reloadable="true" cachingAllowed="false" allowLinking="true" />
        <Context path="/$DSPACE_INSTANCE_NAME/solr" docBase="$DSPACE_INSTALLATION_DIRECTORY/webapps/solr"
                       reloadable="true" cachingAllowed="false" allowLinking="true" />
        <Context path="/$DSPACE_INSTANCE_NAME/oai" docBase="$DSPACE_INSTALLATION_DIRECTORY/webapps/oai"
                       reloadable="true" cachingAllowed="false" allowLinking="true" />
</Host>
```

If the directories do not match the installation directory, you have to create links to these directories.

*Note:* We could also create a tomcat virtual host (see section *Multiple Instances Dspace*), but our current configuration of DSpace Shibboleth login has problems with such a setup, so for now please use the above configuration instead.


### Update Apache Configuration

Add the following in the `/etc/apache2/sites-enabled/https-tomcat6` (or ssl-dspace.conf) file inside the <VirtualHost> element *in case your path is not caught by the LocationMatch*.

```
<Location /$DSPACE_INSTANCE_NAME/xmlui/shibboleth-login>
        AuthType shibboleth
        ShibRequireSession On
        ShibUseHeaders On
        require valid-user
</Location>
```

## Create Databases

### Create DSpace and Utilities Database

* Create user dspace 
```
  sudo -u postgres createuser --username=postgres --no-superuser --pwprompt dspace
```
* Skip this step if the databases already exists

```
cd $DSPACE_WORKSPACE/scripts
sudo make create_databases
```

## Branding

Branding (headers and footers of DSpace web interface) is done by cloning LINDAT Common Theme git repository at `https://redmine.ms.mff.cuni.cz/lindat/lindat-common.git` to directory defined by configuration variable `lindat.common.theme` in `$DSPACE_WORKSPACE/sources/local.properties`. This directory is then symlinked to directory defined by `${ufal.dspace.dir}/webapps/xmlui/themes/UFAL/lib/lindat`.
```
  git clone https://redmine.ms.mff.cuni.cz/lindat/lindat-common.git DIRECTORY_FROM_LOCAL_CONF
```

This is done automatically as a part of `postinstall` target in `$DSPACE_WORKSPACE/scripts/makefile` which is run as a part of the deployment process.

This mechanism ensures, that the instance is always using the latest branding and the branding can be updated independently in the installation directory after the deploy.

## Compilation and Deployment of DSpace

### Interesting fields in dspace.cfg

As a rule of thumb don't use trailing slash

|*Field*|*Value*|*Comments*|
|-------------|--------------|---------|
|dspace.url|${dspace.baseUrl}/xmlui| webapp we are using. No trailing slashes. Not used by /logout (see #686)|

### Set up prerequisities e.g. local libraries

```
sudo make setup
```

### Compile and deploy new DSpace instance

```
sudo make new_deploy
```

### Run initialization scripts

First create an administrator for the dspace instance. Make sure to use the same email address with which you are
registered on the Identity Provided, so that you have the administration rights when login through shibboleth.

```
sudo $DSPACE_INSTALLATION_DIRECTORY/bin/dspace create-administrator
```

Initialize the statistics, we are still in the scripts directory.
```
sudo make init_statistics
```

Initialize the indices
```
sudo make init_indicies
```

Update discovery 
```
sudo make update_discovery
```

Update OAI
```
sudo make update_oai
```

Add a cronjob to update statistics regularly (Do not use sudo to run this command so that the job will added only for the current user)
```
make add_cronjobs
```

Also see section *Initialize Indices and Stats*.

Finally start/restart the server

* If the server is not running
```
cd $DSPACE_WORKSPACE/scripts
sudo make start
```

* If the server is running
```
cd $DSPACE_WORKSPACE/scripts
sudo make restart
```

Once the server starts the instance is ready to use.

### Redeploy DSpace

If any change is made to the local configuration and/or source code, redeploy needs to be done:

```
cd $DSPACE_WORKSPACE/scripts
sudo make deploy
```

## Other useful stuff

### Important makefile targets

* To only compile the code:
```
sudo make compile
```

* To install the compiled code:
```
sudo make install
```

* To compile and install at once:
```
sudo make deploy
```

* If there are only configuration changes. You don't need to compile or deploy the whole dspace, use the following target and restart the server.
```
make update_config
```

*Note:* If you are using previous versions of ant then deploying/updating the application will not update the config files correctly. It will create config files with .new extension. Please update your ant version to 1.8 above.

### Restore a database

```
sudo make restore_database
```

### Update AssestStore path

If you have restored data from 1.6.2 database then also update assetstore path in dspace.cfg to redirect it to the location where 1.6.2 submission's data is actually stored.

change,

```
assetstore.dir = ${dspace.dir}/assetstore
```

to,

```
assetstore.dir = /mnt/DATA/121/home/dspace/installations/dspace/stable/assetstore
```

*Note:* If you also want to make submissions from your own 1.8.2 instance then instead of changing path just copy 1.6.2 assetstore data into your instance assetstore directory.

### Initialize indices and stats

```
sudo make init_indicies
sudo make init_statistics
```

Once the indices and stats are initialized. Add a cron job for following targets to update the indices and solr statistics regularly.

```
sudo make update_indicies
sudo make update_statistics
```

To add the cronjob automatically (Do not use sudo to run this command so that the job will added only for the current user)

*Note:* Sitemaps are regenerated periodically but make sure you have *at least one collection* (or you'll be getting NullPointerExceptions).

### Start/Stop/Restart the servers

Start/Restart/Stop all servers
```
sudo make start
sudo make restart
sudo make stop
```

Start/Restart/Stop individual server 

* Apache
```
sudo make start_apache
sudo make restart_apache
sudo make stop_apache
```
* Tomcat
```
sudo make start_tomcat
sudo make restart_tomcat
sudo make stop_tomcat
```
* Shibboleth
```
sudo make start_shibboleth
sudo make restart_shibboleth
sudo make stop_shibboleth
```
* Handle Server
```
sudo make start_handle_server
sudo make restart_handle_server
sudo make stop_handle_server
```

### Logs

The last compilation or installation logs can be accesses in the directory $DSPACE_WORSKPACE/logs

## Multiple Instances Dspace

To create multiple dspace instances on the same server with single tomcat, we can use the name based virtual hosts.
Add the following in /etc/tomcat6/server.xml to create a new virtual host.

* Be sure that the defaultHost from <Engine> matches name in <Host\*>


```
        <Host name="localhost/$DSPACE_INSTANCE_NAME" debug="0" 
                appBase="$DSPACE_INSTALLATION_DIRECTORY/webapps" 
                autoDeploy="true" unpackWARs="true">

                <Valve className="org.apache.catalina.valves.AccessLogValve"
                        directory="[PATH_OF_LOGS]"
                        prefix="tomcat_access."
                        suffix=".log"
                        pattern="common"
                        resolveHost="false"
                />

                <Context path="/xmlui" docBase="$DSPACE_INSTALLATION_DIRECTORY/webapps/xmlui"
                        reloadable="true" cachingAllowed="false"
                        allowLinking="true"/>
                <Context path="/wiki-test/solr" docBase="$DSPACE_INSTALLATION_DIRECTORY/webapps/solr"
                        reloadable="true" cachingAllowed="false" allowLinking="true" />
        </Host>
```


The installed dspace can be accessed using @http://localhost/$DSPACE_INSTANCE_NAME/xmlui@

* The above code can be automatically inserted using the following target of makefile but you should rather do it manually for better control*

```
cd $DSPACE_WORKSPACE/scripts
sudo make add_virtual_host
```

The virtual host will be created based on your source directory name. If you want to use a different name update the HOST_NAME in variables file.

## Additional changes to the installed server

### apache/tomcat

  * xml+cmdi on specific http headers (#513)
  ** there's an /cite endpoint (under oai webapp) that is used for displaying some of the metadata in form suitable for copy and paste. We are using apache rewrites to "direct" links like HANDLE@format=cite_FORMAT to this endpoint. This might be handled by cocoon matchers in the future.
  * run programs from control panel (#551)
  * aptitude install python-dateutil python-lxml (#611)
  * shibboleth errors (#629)