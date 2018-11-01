## Overview

Ingest is a program for uploading .csv files to Elastic Search. It is written in Clojure. It essentlially converts CSV data to JSON and posts it to Elastic Search via the rest API.

## Settings

The ingest settings are set in config/common.edn

e.g.
```clojure

; common configuration goes in here
{:use-fake-data    true
 :batch-size       100000
 :poll-interval-ms 5000
 :elastic-search   {:url      "http://localhost:9200"
                    :username "elastic"
                    :password "changeme"}}

```

The user settings a set in per-user settings

```clojure

{:batch-size       50000
 :poll-interval-ms 15000
 :inbound-dir      "data dir" ;;; e.g. /var/ingest/data or c:/elastic/data 
 :elastic-search   {:url "http://elasticsearch:9200"}}

```
