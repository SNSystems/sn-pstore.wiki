# Autobahn WebSocket Test Suite

These notes describe use of the [Autobahn WebSocket protocol test suite](https://github.com/crossbario/autobahn-testsuite) to exercise and test the WebSocket implementation in the pstore-http library. 

Create a directory to contain the test suite and results:

    paul@ubuntu~$ mkdir wstest
    paul@ubuntu~$ cd wstest

Create a new virtualenv and install the Autobahn testsuite:

    paul@ubuntu:~/wstest$ virtualenv venv
    paul@ubuntu:~/wstest$ source venv/bin/activate
    (wstest) paul@ubuntu:~/wstest$ pip install autobahntestsuite

We now have the wstest tool:

    (wstest) paul@ubuntu:~$ which wstest
    /home/paul/wstest/bin/wstest
    (wstest) paul@ubuntu:~$ wstest -a
    Autobahn 0.10.9
    AutobahnTestSuite 0.8.1
    (wstest) paul@ubuntu:~$ 

Create a configuration file `~/wstest/fuzzingclient.json`:

    {
        "outdir": "./report",
        "servers": [ {
            "agent": "pstore-httpd",
            "url": "ws://127.0.0.1:8080"
        } ],
        "cases": ["*"],
        "exclude-cases": [],
        "exclude-agent-cases": {}
    }

This configures wstest so that it will exercise a server running on localhost and listening to port 8080 (the default for `pstore-httpd`).

In a separate terminal, start pstore-httpd:

    paul@ubuntu~$ pstore-httpd
    2019-04-19T16:42:57+0200 - http - info - initializing on port: 8080
    2019-04-19T16:42:57+0200 - http - info - starting server-loop

Run the test suite:

    (venv) paul@ubuntu:~/wstest$ wstest -m fuzzingclient
    Using implicit spec file 'fuzzingclient.json'
    Loading spec from /home/paul/wstest/fuzzingclient.json
    
    Using Twisted reactor class <class 'twisted.internet.epollreactor.EPollReactor'>
    Using UTF8 Validator class <type 'wsaccel.utf8validator.Utf8Validator'>
    Using XOR Masker classes <type 'wsaccel.xormask.XorMaskerNull'>
    
    Autobahn Fuzzing WebSocket Client (Autobahn Testsuite Version 0.8.1 / Autobahn Version 0.10.9)
    Ok, will run 517 test cases against 1 servers

Once complete, there will be a directory full of files in `~/wstest/report` containg JSON and HTML result. Begin by opening `~/wstest/report/index.html`.

# JSONTestSuite

This note describes the use of [nst/JSONTestSuite]() to exercise and test the `pstore-json` library.

Clone the JSONTestSuite repository:

    paul@ubuntu:~$ git clone https://github.com/nst/JSONTestSuite.git

Modify the `run_test.py` sources. There is a collection of JSON parsers that the test suite understands in a dictionary named `programs`. We must add a `pstore-json` key to the dictionary. The `commands` member of the new value should be the full path of the `pstore-json` tool.

    programs = {
        "pstore-json": {
            "url":"https://github.com/SNSystems/pstore/",
            "commands": [ "/Users/paul//pstore/build_linux/bin/pstore-json" ]
         },
         "Bash JSON.sh 2016-08-12":
            {
                 "url":"https://github.com/dominictarr/JSON.sh",

Run the `run_test.py` tool. When complete, the results can be views in `results/parsing.html`.