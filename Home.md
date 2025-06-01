# liveGnuplot

## What is liveGnuplot?
Over a period of years, I have written many scripts that capture data from 'live' or (quasi) realtime systems. Mostly, they were a re-hash of some prior instance of a similar script. Sometimes I would add some features, optimize the code in some way, or fix a bug here or there. The number of scripts has grown, and there are a couple of exaples of those included here. 

The basic idea has always been to capture data to files that are compatible with the [gnuplot](http://www.gnuplot.info/) graphing package. My most common use case has been to wrap gnuplot in a script that continuously plots a series of daily log files, updating on a periodic basis so that a quasi realtime plot of things like environmental parameters can be visualized. The standard data file format has always been a time-of-day column, and a Y-data column, that gnuplot can simply read and turn into a graph. This will be the target for the initial version, however greater versatility is anticipated.

## What role/purpose does it serve?

This project is an attempt to unify and generalize the scripting I've tended to use. It allows for a JSON-based configuration to be followed, and capturing live data according to a reasonably well defined set of rules/descriptors and to copy/store those realtime data to a few defined storage types. The initial work (as this is being written) will be to capture data from MQTT brokers, parse and store the data in disk based log files. Other storage methods have been envisioned (relational DB engines), and the initial goundwork to accomodate those stores has been laid.

## What are the goals for the project?

The immediate goal is to have something that is versatile enough to be able to retire the plethora of standalone scripts that are all more or less similar, undocumented, and scattered across a variety of hosts (all Linux, the primary target platform). I will use the tool as the day-to-day tool for data capture and plotting. As time progresses, new features and use cases will be added, especially the intergration of new stores and data sources. 

Data sources presently imagined: **MQTT brokers (initial support)**, EPICS Channel Access, _ad hoc_ scripts.
Data stores imagined: **filesystem files**, relational databases (**Postgresql**, mySQL, SqlLite), influxDb, MQTT Topics, EPICS C-A PVs, network APIs such as RESTful web APIs.




