## Table of Contents

* [Introduction](#introduction)
* [The Role of the Broker](#the-role-of-the-broker)
* [Exploring](#exploring)

## Introduction

pstore is an append-only storage library. An append-only design has a number of properties that make it a good fit for the program-repository project.

- It provides simple Multi-Version Concurrency Control (MVCC). As new objects and new versions of existing objects are written to the file, the older copies (and, importantly, the older index records) remain available.

- Objects in committed transactions are immutable. This enables access to these transactions to be performed without locks even when multiple threads or processes access the data simultaneously.

- Simplicity. We can gain these benefits even with a relatively simple implementation.

However, as the saying goes, “There’s no such thing as a free lunch” and these benefits come at a cost. As the store contents are updated, the file grows continuously: old, obsolete, data remains, bloating the file. Each time a transaction is committed there are objects that are candidates for removal. If we assume that the user is only interested in the most recent contents of the file, then the index records for any prior transaction are unnecessary. To resolve this problem, we need to perform occasional garbage collection to remove the unnecessary data.

Garbage collection is a potentially expensive process requiring use to discover which objects are “live” (in use) and which should be removed. We copy the data associated with each live object to a new file. This means that we need to balance the bloat in the store file against the cost of garbage collecting. Garbage collecting too frequently wastes time (and potentially reduces the performance of the host machine). Garbage collecting insufficiently often wastes disk space.

Since committing a transaction results in “dead” data in the file, it seems natural that the process to initiate garbage collection is tied to transaction commit.

## The Role of the Broker

The broker’s primary function is to manage the process responsible for garbage collection for a specific pstore file.

To do this we have a named communication pipe to which pstore clients write when a transaction is committed, and to which the broker listens. When a "commit" message is received, the broker starts the GC process; subsequent messages about commits to the same file are ignored until the GC process exits.

Suplementary to this, the broker also acts as a means for us to see what’s going on in these, otherwise invisible, background processes.

Whilst the garbage collector runs, it pushes feedback to the broker to describe its state (*note that this part is not yet implemented.*) The GC initially idles, waiting for the pstore file to become quiescent: when no processes are reading from or writing to the file. It then begins to copy the live data. If the file is accessed during the copy, we abandon it and return to the initial idle state.

A tool such as the pstore-broker-ui can subscribe to this data to display real-time progress to the user.

## Exploring 

> _Note_
> 
> In the steps below, it is assumed that:
> 
> 1. You’re using a bash-like shell.
> 1. You have a clone of the [pstore project](https://github.com/SNSystems/pstore) available.
> 1. The pstore tools are installed or on the path.
> 1. [npm](http://npmjs.com) is installed and on the path.

Try something like the following:

~~~bash
DB=~/db.db
SRC=~/pstore

pstore-brokerd &
cd $SRC

cd tools/broker_ui
npm install
npm start &

cd -
rm $DB
find . -type f -print | head -n 1000 | xargs -n 1 pstore-write --compact=background $DB
~~~

Let’s pick this apart one step at a time…

~~~bash
DB=~/db.db
SRC=~/pstore
~~~
We set a couple of variables that define the files we’re going to access. `DB` is the path to the pstore file used in this demo, `SRC` is the path to the pstore clone. The values of these variables should be adjusted to suit your setup.

~~~bash
pstore-brokerd &
~~~

Start the broker daemon and disconnect it from the terminal. It continues to run in the background.

~~~bash
cd pstore
~~~
Go to the directory containing the pstore source code on your machine.

~~~bash
cd tools/broker_ui
npm install
npm start &
~~~

This will get us to the directory containing the broker-ui sources. We then install all of its dependencies and finally start the process. This is a GUI program so we can disconnect it from the terminal.

~~~bash
cd -
rm $DB
find . -type f -print | head -n 1000 | xargs -n 1 pstore-write --compact=background $DB
~~~

We go back back to the pstore root directory and delete any existing database at `$DB`. Finally we run pstore-write to copy the first 1000 files in the source tree --- one file per transaction --- into the pstore file at `$DB`. As each file is written you should see the graph showing the commit-rate and the number of transactions changing.

What’s happening here is that pstore-write is sending a message to the broker when each transaction is committed. The broker-ui registers with the broker to that it is told about these messages and can display their effect to the user.

To finish up, you can quit from the pstore-broker-ui GUI application and ask the broker to exit with `kill %1`.