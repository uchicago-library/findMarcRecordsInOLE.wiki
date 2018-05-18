## How to run the command-line application

In order to run the command-line application, you must have the following environment variables set.

1. SOLR_INDEX is the url for your organization's catalog Solr index
1. OLE_INDEX is the url for your SRU API

You can do this by either  defining the variables in your shell configuration file or just on the command-line. If you put it in your config file it will be remembered across multiple sessions. If you just enter them on the command line it will be forgotten as soon as you close your current session.

```bash
$ export SOLR_INDEX=[url of ole solr index]
$ export OLE_INDEX=[url of ole sru api]
$ find_records -h
usage: find_records searching [-h] [-f FIELD_LOOKUP | -fl FIELD_LABEL_LOOKUP]
                              [-sf SUBFIELD_LOOKUP]
                              [-sfl SUBFIELD_LABEL_LOOKUP] [--extract_records]
                              query_term

positional arguments:
  query_term            A string that you want to search the OLE index stemmed
                        for matching results

optional arguments:
  -h, --help            show this help message and exit
  -f FIELD_LOOKUP, --field_lookup FIELD_LOOKUP
                        The specific MARC field that you are searching in
  -fl FIELD_LABEL_LOOKUP, --field_label_lookup FIELD_LABEL_LOOKUP
                        The label for the specific MARC field that you are
                        searching in
  -sf SUBFIELD_LOOKUP, --subfield_lookup SUBFIELD_LOOKUP
                        The MARC sub field cod for the specific subfield field
                        that you are searching in
  -sfl SUBFIELD_LABEL_LOOKUP, --subfield_label_lookup SUBFIELD_LABEL_LOOKUP
                        The label for the specific MARC subfield that you are
                        searching in
  --extract_records     Use this flag if you don't actually want to save the
                        records to disk yet
```