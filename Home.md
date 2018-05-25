## How to run the command-line application

In order to run the command-line application, you must have the following environment variables set.

1. SOLR_INDEX is the url for your organization's catalog Solr index
1. OLE_INDEX is the url for your SRU API

You can do this by either  defining the variables in your shell configuration file or just on the command-line. If you put it in your config file it will be remembered across multiple sessions. If you just enter them on the command line it will be forgotten as soon as you close your current session.

```bash
$ export SOLR_INDEX=[url of ole solr index]
$ export OLE_INDEX=[url of ole sru api]
$ find_records -h
```