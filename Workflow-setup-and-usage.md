## Prerequisites: 

0. Have Python 2.7+ and Java 1.8+ SDK installed on the machine.

1. AAC Workflow folders setup
     * Setup a root directory that should contain all aac files in environmental variable $AAC_ROOT. It should be updated in file https://github.com/american-art/aac-alignment/blob/master/auto_workflow/paths.sh
     * `cd $AAC_ROOT`
     * `git clone https://github.com/american-art/aac-alignment.git`
     * `mkdir aac-software` (Use 2 and 3 to update this directory)
     * `mkdir aac-dependencies` (Use 4 to update this directory)
     * `mkdir aac-repos`

2. Apache Spark and Hadoop binaries
     * `cd $AAC_ROOT/aac-softwares` 
     * `wget http://archive.cloudera.com/cdh5/cdh/5/spark-1.5.0-cdh5.5.0.tar.gz`
     * `tar -xvzf spark-1.5.0-cdh5.5.0.tar.gz`
     * `wget http://archive.cloudera.com/cdh5/cdh/5/hadoop-2.6.0-cdh5.5.0.tar.gz`
     * `tar -xvzf hadoop-2.6.0-cdh5.5.0.tar.gz` 

3. Karma
     * `cd $AAC_ROOT/aac-softwares`
     * `git clone https://github.com/usc-isi-i2/Web-Karma`
     * `git checkout development`
     * `git pull`
     * `mvn clean install -Dmaven.test.skip=true`
     * `cd karma-web`
     * Use `mvn jetty:run` to start Karma UI at http://localhost:8080 for creating models
     * Kill Karma UI process and `cd karma-spark`
     * `mvn install -P shaded -Dmaven.test.skip=true`

4. Dig and Karma Dependencies
     * `cd $AAC_ROOT/aac-dependencies`
     * `mkdir karma`
     * Find Karma home folder, generally created in /home/<user>/karma when installing Karma (3). Once found, copy all contents from that karma folder to this karma folder.
     * Copy entire all contents from aac-alignment karma (https://github.com/american-art/aac-alignment/tree/master/karma) to this karma folder.
     * `zip -r karma.zip karma`
     * Copy dig workflow files "python-lib.zip" from https://github.com/american-art/aac-alignment/blob/master/auto_workflow/python-lib.zip.
     * Ideally, "python-lib.zip" should be generated from https://github.com/usc-isi-i2/dig-workflows using latest code.

5. SSH setup for automated github check-in (Ref: http://www.w3docs.com/snippets/git/how-to-generate-ssh-key-for-git.html)
     * check current available keys with `ls -la ~/.ssh`. Default name is id_rsa.pub
     * If any  key doesn't exist, then type `ssh-keygen -t rsa -b 4096 -C "[your github's email]"`
     * `eval "$(ssh-agent -s)"`
     * `ssh-add ~/.ssh/id_rsa`
     * Go to your github account->Settings->SSH and GPG Keys->New SSH Key
     * Enter title and paste key obtained using `cat ~/.ssh/id_rsa.pub`

## Server(s) setup

1. Apache Fuseki for Triple Store and Sparql endpoint
     * Go to directory where you want to create triple store. Should have large space depending on total data size
     * `wget http://mirror.cogentco.com/pub/apache/jena/binaries/apache-jena-fuseki-2.4.1.tar.gz`
     * `tar -xvzf apache-jena-fuseki-2.4.1.tar.gz`
     * `cd apache-jena-fuseki-2.4.1`
     * Run `./fuseki-server` and add two new "persistent" dataset named, 'american-art' and 'american-art-dev' at http://localhost:3030/manage.html in browser. 
     * Kill the server process and do `cd <fuseki_dir>/run/configuration`
     * Update files `american-art` and `american-art-dev` as shown below. ([american-art](https://github.com/american-art/aac-alignment/wiki/Workflow-setup-and-usage#american-artttl-update-tdblocation-correctly), [american-art-dev](https://github.com/american-art/aac-alignment/wiki/Workflow-setup-and-usage#american-art-devttl-update-tdblocation-correctly))
     * Run `./fuseki-server &` to start fuseki server at http://localhost:3030

2. HTTP Web Server for Pubby
    * Setup http server of your choice e.g. Apache Tomcat 
    * Setup apache tomcat and start http server.
    * Go to http://localhost:8080 in browser and add web-app "american-art"
    * Update file `<tomcat_directory>/webapps/american-art/WEB-INF/config.ttl` as shown [below](https://github.com/american-art/aac-alignment/wiki/Workflow-setup-and-usage#configttl).
    * pubby configuration and other files are maintained at https://github.com/american-art/pubby 
    * Run `./startup.sh &` to start http pubby server at http://localhost:8080

3. Lightweight Python Flask based server for various administrative tasks
    * Flask server file is located at https://github.com/american-art/aac-alignment/blob/master/auto_workflow/remote_auto_update.py
    * Ensure that correct python 2.7+ dependencies are satisfied.
    * Run `python remote_auto_update.py &` to start flask server at http://localhost:5000

4. Reverse proxy server for managing all servers
    * Setup http web reverse proxy server of your choice. e.g. Apache Nginx
    * Generally nginx is installed at `/etc/nginx`
    * Update file `/etc/nginx/conf.d/american-art.conf`as shown [below](https://github.com/american-art/aac-alignment/wiki/Workflow-setup-and-usage#american-artconf).
    * Use `service nginx start/stop/restart` after any update in configuration files
    * After correct proxy setups below different endpoint should be mapped:
        * (Fuseki) http://localhost:3030 -> http://data.americanartcollaborative.org:3030
        * (Sparql) http://localhost:3030/american-art/query -> http://data.americanartcollaborative.org/sparql
        * (Sparql dev) http://localhost:3030/american-art-dev/query -> http://data.americanartcollaborative.org/sparql_dev
        * Tomcat manager -> http://data.americanartcollaborative.org:8080/manager
        * Pubby -> http://data.americanartcollaborative.org
        * (Flask) http://localhost:5000 -> http://data.americanartcollaborative.org:5000 

### american-art.ttl (Update tdb:location correctly)
```
@prefix :      <http://base/#> .
@prefix tdb:   <http://jena.hpl.hp.com/2008/tdb#> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix ja:    <http://jena.hpl.hp.com/2005/11/Assembler#> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
@prefix fuseki: <http://jena.apache.org/fuseki#> .

:service_tdb_all  a                   fuseki:Service ;
        rdfs:label                    "TDB american-art" ;
        fuseki:dataset                :tdb_dataset_readwrite ;
        fuseki:name                   "american-art" ;
        fuseki:serviceQuery           "query" , "sparql" ;
        fuseki:serviceReadGraphStore  "get" ;
        fuseki:serviceReadWriteGraphStore
                "data" ;
        fuseki:serviceUpdate          "update" ;
        fuseki:serviceUpload          "upload" .

:tdb_dataset_readwrite
        a             tdb:DatasetTDB ;
        tdb:location  "/opt/apache-jena-fuseki-2.4.0/run/databases/american-art";
        tdb:unionDefaultGraph true; .
```

### american-art-dev.ttl (update tdb:location correctly)
```
@prefix :      <http://base/#> .
@prefix tdb:   <http://jena.hpl.hp.com/2008/tdb#> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix ja:    <http://jena.hpl.hp.com/2005/11/Assembler#> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
@prefix fuseki: <http://jena.apache.org/fuseki#> .

:service_tdb_all  a                   fuseki:Service ;
        rdfs:label                    "TDB american-art-dev" ;
        fuseki:dataset                :tdb_dataset_readwrite ;
        fuseki:name                   "american-art-dev" ;
        fuseki:serviceQuery           "query" , "sparql" ;
        fuseki:serviceReadGraphStore  "get" ;
        fuseki:serviceReadWriteGraphStore
                "data" ;
        fuseki:serviceUpdate          "update" ;
        fuseki:serviceUpload          "upload" .

:tdb_dataset_readwrite
        a             tdb:DatasetTDB ;
        tdb:location  "/opt/apache-jena-fuseki-2.4.0/run/databases/american-art-dev" ;
        tdb:unionDefaultGraph true .

```
### american-art.conf
```
server {
	listen 80;
	listen [::]:80;

	# Add index.php to the list if you are using PHP
	index index.html index.htm index.nginx-debian.html;

	server_name data.americanartcollaborative.org;

	# location / {
		# First attempt to serve request as file, then
		# as directory, then fall back to displaying a 404.
		# try_files $uri $uri/ =404;
	# }
	
	# fuseki
	location /sparql {
		proxy_set_header Host $host;
		proxy_buffering off;
		proxy_pass http://localhost:3030/american-art/query;
	}

	location /sparql_dev {
		proxy_set_header Host $host;
		proxy_buffering off;
		proxy_pass http://localhost:3030/american-art-dev/query;
	}

	# auto update interface
	location /auto_update/ {
		proxy_set_header Host $host;
		proxy_buffering off;
		proxy_pass http://localhost:5000/;

		#proxy_http_version 1.1;
        	#proxy_set_header Upgrade $http_upgrade;
        	#proxy_set_header Connection "upgrade";
	}
	
	# tommcat (pubby)
	location / {
		# proxy_set_header X-Real-IP  $remote_addr;
		# proxy_set_header X-Forwarded-For $remote_addr;
		# proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        	# proxy_redirect off;
		proxy_set_header Host $host;
		proxy_buffering off;
		proxy_pass http://localhost:8080/american-art/;
	}

	# deny access to .htaccess files, if Apache's document root
	# concurs with nginx's one
	#
	#location ~ /\.ht {
	#	deny all;
	#}
}
```

### config.ttl
```
# Pubby Example Configuration
#
# This configuration connects to the DBpedia SPARQL endpoint and
# re-publishes on your local machine, with dereferenceable
# localhost URIs.
#
# This assumes you already have a servlet container running
# on your machine at http://localhost:8080/ .
#
# Install Pubby as the root webapp of your servlet container,
# and make sure the config-file parameter in Pubby's web.xml
# points to this configuration file.
#
# Then browse to http://localhost:8080/ .

# Prefix declarations to be used in RDF output
@prefix conf: <http://richard.cyganiak.de/2007/pubby/config.rdf#> .
@prefix meta: <http://example.org/metadata#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#> .
@prefix dbpedia: <http://localhost:8080/resource/> .
@prefix p: <http://localhost:8080/property/> .
@prefix yago: <http://localhost:8080/class/yago/> .
@prefix units: <http://dbpedia.org/units/> .
@prefix geonames: <http://www.geonames.org/ontology#> .
@prefix prv:      <http://purl.org/net/provenance/ns#> .
@prefix prvTypes: <http://purl.org/net/provenance/types#> .
@prefix doap:     <http://usefulinc.com/ns/doap#> .
@prefix void:     <http://rdfs.org/ns/void#> .
@prefix ir:       <http://www.ontologydesignpatterns.org/cp/owl/informationrealization.owl#> .

# Server configuration section
<> a conf:Configuration;
    # Project name for display in page titles
    conf:projectName "American Art";

    # Homepage with description of the project for the link in the page header
    conf:projectHomepage <http://americanartcollaborative.org/>;

    # The Pubby root, where the webapp is running inside the servlet container.
    conf:webBase <http://data.americanartcollaborative.org/>;

    # URL of an RDF file whose prefix mapping is to be used by the
    # server; defaults to <>, which is *this* file.
    conf:usePrefixesFrom <namespace.rdf>;

    # If labels and descriptions are available in multiple languages,
    # prefer this one.
    # conf:defaultLanguage "en";

    # dataset
    conf:dataset [
        conf:sparqlEndpoint <http://localhost:3030/american-art/query>;
        conf:datasetBase <http://data.americanartcollaborative.org/>;

        conf:multiURIMapping [
                conf:multiURIPrefix "cbm";
                conf:multiURIBase <http://data.crystalbridges.org/>;
                conf:multiURIName "Crystal Bridges Museum of American Art";
                conf:multiURIHomepage <http://crystalbridges.org/>;
        ];

        conf:multiURIMapping [
                conf:multiURIPrefix "wam";
                conf:multiURIBase <http://data.thewalters.org/>;
                conf:multiURIName "The Walters Art Museum";
                conf:multiURIHomepage <http://thewalters.org/>;
        ];
    ];
    .
```

## Workflow execution
* If you made it through all the prerequisites and server setups, then you can start using workflow scripts for applying models and other smaller tasks.

### Applying models on development triple store 
* `cd $AAC_ROOT/aac-alignment/auto_workflow` 
* `git pull`
* `source paths.sh`
* `./remote_auto_update_dev.sh <museum>` to generate RDF from given models and upload data to "american-art-dev"
* Verify data by trying out different querying http://data.americanartcollaborative.org/sparql_dev or http://localhost:3030/american-art-dev/query
* Below are two query that one can try:
    1. `select ?g where { graph ?g {} }`
    2. `select * where { graph <http://data.americanartcollaborative.org/<museum>> {?s ?p ?o} } limit 100`

### Applying models on production triple store 
* `cd $AAC_ROOT/aac-alignment/auto_workflow` 
* `git pull`
* `source paths.sh`
* `./remote_auto_update_pro.sh <museum>` to generate RDF from given models and upload data to "american-art"
* Verify data by trying out different querying http://data.americanartcollaborative.org/sparql or http://localhost:3030/american-art/query
* Below are two query that one can try:
    1. `select ?g where { graph ?g {} }`
    2. `select * where { graph <http://data.americanartcollaborative.org/<museum>> {?s ?p ?o} } limit 100`

### Misc scripts
* `cd $AAC_ROOT/aac-alignment/auto_workflow` 
* `git pull`
* `auto_import.py` - Used for dropping and re-uploading RDF data based on ".n3.zip" files inside different folders under a given **museum**'s root directory. It will also create a `consolidated_data.n3.zip` file in root directory.
* `auto_import_from_url.py <config.json>` - Used for import data from a config file which contains the url of data files (`data_file_config.json` is an example).
* `auto_workflow.py` - Used to read **museum** specific configurations and setup Apache Spark workflow. Do not run this directly (it needs to be run by spark-submit), run it from `remote_auto_update.py`.
* `config.py` - Used to set high level configurations like adding new **museum**.
* `drop_graph.py dev|pro <museum>` - Used to clean repo directory and development|production triple store for a give  **museum**.
* `drop_graph.py dev|pro .` - Used to clean repo directory and development|production triple store for all museums.
* `paths.sh` - Used to setup dependency paths required for workflow.
* `remote_auto_update.py` - Used to setup flask server for various administrative tasks.
* `remote_auto_update_dev|pro.sh` - Used to run automate workflow by getting latest data/models from github, applying models, generating RDF in .n3.zip, pusing RDF files to github and pushing RDF to triple store.
* `remote_auto_update_dev_build_only.sh` - The only difference to `remote_auto_update_dev.sh` is that this script will NOT upload data to triple store.
* `workflow_config_<museum>.py` - Used to define **museum** specific configurations

