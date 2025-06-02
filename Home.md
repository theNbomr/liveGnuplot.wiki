# liveGnuplot

## What is liveGnuplot?
Over a period of years, I have written many scripts that capture data from 'live' or (quasi) realtime systems. Mostly, they were a re-hash of some prior instance of a similar script. Sometimes I would add some features, optimize the code in some way, or fix a bug here or there. The number of scripts has grown, and there are a couple of examples of those included here. 

The basic idea has always been to capture data to files that are compatible with the [gnuplot](http://www.gnuplot.info/) graphing package. My most common use case has been to wrap gnuplot in a script that continuously plots a series of daily log files, updating on a periodic basis so that a quasi realtime plot of things like environmental parameters can be visualized. The standard data file format has always been a time-of-day column, and a Y-data column, that gnuplot can simply read and turn into a graph. This will be the target for the initial version, however greater versatility is anticipated.

## What role/purpose does it serve?

This project is an attempt to unify and generalize the scripting I've tended to use. It allows for a JSON-based configuration to be followed, and capturing live data according to a reasonably well defined set of rules/descriptors and to copy/store those realtime data to a few defined storage types. The initial work (as this is being written) will be to capture data from MQTT brokers, parse and store the data in disk based log files. Other storage methods have been envisioned (relational DB engines), and the initial goundwork to accomodate those stores has been laid.

## What are the goals for the project?

The immediate goal is to have something that is versatile enough to be able to retire the plethora of standalone scripts that are all more or less similar, undocumented, and scattered across a variety of hosts (all Linux, the primary target platform). I will use the tool as the day-to-day tool for data capture and plotting. As time progresses, new features and use cases will be added, especially the integration of new stores and data sources. 

* Data sources presently imagined: 
  * **MQTT brokers (initial support)**, 
  * [EPICS](https://epics-controls.org/) Channel Access, 
  * _ad hoc_ scripts.

* Data stores imagined: 
  * **filesystem files**, 
  * relational databases (**Postgresql**, mySQL, SqlLite), 
  * influxDb, 
  * Google Sheets, 
  * MQTT Topics, 
  * EPICS C-A PVs,
  * other network APIs such as RESTful web APIs.

## Design objectives

The tool is intended to be simple enough that an unsophisicated Linux (or other, maybe) installation will be able to support the data archival and storage process. A commandline-only implementation is intended to provide the possibility of integration with system startup scripting so that the process can be restarted automatically on reboot. No graphical environment should be required. The configuration should be performed using a format that is human readable, and human configurable, but also can be machine generated using web tools or other tools. A GUI tool solely for the purpose of crafting a valid configuration file might be a useful addition. 

The JSON file/data format has been chosen as the initial configuration format. I have only just started to acquaint myself with its virtues and drawbacks, so it's hard to say whehther this will stay, long term. So far, JSON seems no better or worse than XML, which is the other widely used format for such data, and JSON seems more than adequate to the task. I have chosen to bastardize the JSON standard by adding a leading '#' comment-line notation, which gets stripped as the file is initially read. Not sure how long this will be retained, but it's really helpful right now in the early development stages.

I don't think JSON specifically supports the concept of 'include' files, but this seems like a natural objective when the inevitable unweildiness of large configurations takes place. I foresee adding some kind of configuration notsation in JSON to support this, kind of early-on-ish. I think it may contribute a useful structure to the configuration and may minimize long term support effort by re-using design and code; we shall see...

As the program is being developed purely in Perl, I may elect to translate it to some other language at some point. I am trying to minimize the requirements of external support modules and other Perl-isms. This introduces conflicting objectives, since a couple of modules provide a LOT of the heavy lifting. Particularly the JSON::Path module for parsing the config file, and the incoming data that are formatted in JSON notation (using Tasmota MQTT data in initial testing). Also, the Perl MQTT Client module, which may or may not be similarly implemented in other languages.

## Random implementation notes

One of the challenges in the code has always been to acquire data asynchronously as MQTT subscriber events, and then to figure out how to handle the specific data for parsing and storage. The only [Perl MQTT Client Module](https://metacpan.org/pod/Net::MQTT::Simple) that I could find that seemed well enough documented to use doesn't seem to provide any way to relate the subscription to any other client metadata. Specifically, at run-time it is necessary to acquire metadata to use in decoding/parsing the runtime data, then to determine how that particular data is to be stored. Using the Perl Net::MQTT::Client module, there is no way to attach the metadata to the rest of the data in the callback handler. There are a large number of MQTT options, and only the barest minimum of MQTT functionality has been implemented. Not sure how much other stuff will be implemented in the early revisions.

The only solution I could easily think of was to make the callback handler into part of a Perl Object where the blessed metadata can be uniquely accessed by the handler. This is not at all as clean as I'd like, but is the best I could come up with. It took a lot of fiddling and trial-and-error testing to get it to work. It would not have been possible without the use of the _curried_ CODEREFs that I found online (NOTE to self: lookup the reference and post it here).  It seems a bit hackish to me, since I cannot really understand **how** it works; only that it soes seem to work.












