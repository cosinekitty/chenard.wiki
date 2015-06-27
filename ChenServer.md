# ChenServer

## Introduction
ChenServer is a version of the [[Chenard|Home]] chess engine that enables programmers to add chess functionality to any client software that can communicate using a TCP socket.  ChenServer is written in C++11, currently builds using Visual Studio 2013, and runs on Windows, but it could be ported to other operating systems.  The client software may communicate by sending an HTTP GET request or a very terse command on the TCP socket that is terminated by a single newline ('\n') character.

## Building the code
To build ChenServer, clone the [[Chenard repository|https://github.com/cosinekitty/chenard/]] from Github.  Use Visual Studio 2013 to open the solution file `chenard.sln`. For best performance, choose Build / Configuration Manager, select Release from the "Active solution configuraiton" pulldown, then Close.  Chose Build / Rebuild Solution.  When you are finished, there will be a directory called `Release` inside the directory where you cloned the Chenard repository. It will contain the executable `chenserver.exe`.  It is a good idea to copy `chenserver.exe` to some other unrelated directory where you can run it.

## Running ChenServer
There are two different ways to run ChenServer based on the command line parameters you give it.

The `-s` option reads all commands from standard input and writes all responses to standard output:

    chenserver -s

The `-p` option communicates over the specified TCP port.  The `<port>` must be a valid port number in the range 1..65535.

    chenserver -p <port>

## A simple demo using the `-s` option

Try opening a command prompt and running ``chenserver -s``.  You will see the program just sits there with a command prompt.  Enter the command ``status``.  You will see something like the following:

<pre>
    16:19:32 C:\test&gt;<b>chenserver -s</b>
    <b>status</b>
    * rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1
</pre>
