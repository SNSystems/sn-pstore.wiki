# Test Suites

## Table of Contents

* [Autobahn WebSocket Test Suite](#autobahn-websocket-test-suite)
    * [Configure the host](#configure-the-host)
    * [Run the tests](#run-the-tests)
    * [Inspecting the results](#inspecting-the-results)
* [JSONTestSuite](#jsontestsuite)


## Autobahn WebSocket Test Suite

These notes describe use of the [Autobahn WebSocket protocol test suite](https://github.com/crossbario/autobahn-testsuite) to exercise and test the WebSocket implementation in the pstore-http library. 

### Configure the host

Create a directory to contain the test suite configuration and results:

    $ mkdir wstest
    $ cd wstest

Create a directory for the configuration file:

    $ mkdir config

Create a configuration file `wstest/config/fuzzingclient.json`:

    {
        "servers": [
            { "url": "ws://host.docker.internal:8080" }
        ],
        "outdir": "./reports/clients",
        "cases": ["*"],
        "exclude-cases": [
            "12.*",
            "13.*"
        ],
        "exclude-agent-cases": {}
    }

This configures wstest so that it will exercise a server running on the host machine and listening to port 8080 (the default for pstore-httpd). We exclude the tests in groups 12 and 13 since they exercise WebSocket compression which the library does not currently support.

> Note that, at the time of writing, the pseudo DNS address `host.docker.internal` — which acts as a proxy for the host’s IP address — is only supported by Docker for Mac and Docker for Windows. On other platforms, please substitute the true IP address of the host machine (see also [this Docker PR](https://github.com/docker/libnetwork/pull/2348)).

In a separate terminal, start pstore-httpd:

    $ pstore-httpd
    2019-04-19T16:42:57+0200 - http - info - initializing on port: 8080
    2019-04-19T16:42:57+0200 - http - info - starting server-loop

### Run the tests

Run the test suite:

    $ docker run -it --rm \
        -v "${PWD}/config:/config" \
        -v "${PWD}/reports":/reports \
        --name fuzzingserver \
        crossbario/autobahn-testsuite \
        wstest \
        --mode fuzzingclient \
        --spec /config/fuzzingclient.json

### Inspecting the results

Once complete, there will be a directory full of files in `wstest/report` containing JSON and HTML results. Begin by opening `wstest/reports/clients/index.html`.

To automate the process, a simple Python script can discover any failing tests:

~~~~python
#!/usr/bin/env python                                                                                                                                          
from __future__ import print_function                                                                                                                          
import fnmatch                                                                                                                                                 
import json                                                                                                                                                    
import os                                                                                                                                                      
                                                                                                                                                               
def results_files (path):                                                                                                                                      
    for root, dirs, files in os.walk (path, topdown=True):                                                                                                     
        for file_name in files:                                                                                                                                
            if fnmatch.fnmatch (file_name, "pstore_httpd_case_*.json"):                                                                                        
                yield os.path.join (root, file_name)                                                                                                           
                                                                                                                                                               
                                                                                                                                                               
def failed_tests ():                                                                                                                                           
    for path in results_files (os.getcwd ()):                                                                                                                  
        with open (path) as f:                                                                                                                                 
            result = json.load (f)                                                                                                                             
            if result ['behavior'] == 'FAILED':                                                                                                                
                yield path                                                                                                                                     
                                                                                                                                                               
                                                                                                                                                               
if __name__ == '__main__':                                                                                                                                     
    for p in failed_tests ():                                                                                                                                  
        print (p)                                                                                                                                              
~~~~

## JSONTestSuite

This note describes the use of [nst/JSONTestSuite]() to exercise and test the `pstore-json` library.

Clone the JSONTestSuite repository:

    paul@ubuntu:~$ git clone https://github.com/nst/JSONTestSuite.git

Modify the `run_test.py` sources. There is a collection of JSON parsers that the test suite understands in a dictionary named `programs`. We must add a `pstore-json` key to the dictionary. The `commands` member of the new value should be the full path of the `pstore-json` tool.

    programs = {
        "pstore-json": {
            "url":"https://github.com/SNSystems/pstore/",
            "commands": [ "/Users/paul/pstore/build_linux/bin/pstore-json" ]
         },
         "Bash JSON.sh 2016-08-12":
            {
                 "url":"https://github.com/dominictarr/JSON.sh",

Run the `run_test.py` tool. When complete, the results can be views in `results/parsing.html`.