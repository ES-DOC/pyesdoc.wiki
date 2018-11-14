# Introduction to pyesdoc

## Installation

```
pip install pyesdoc
```

## Setup

```
# Import library.
import pyesdoc

# Import cim v2 schema.
import pyesdoc.ontologies.cim.v2 as cim
```

## Search

```
# Search remote archive: CMIP6 experiments.
experiments = pyesdoc.search('cmip6', 'experiment')

# Search result is iterable.
for i in experiments:
    print i.name

# Load a document from remote archive.
e = experiments.load_document('1pctCO2')
```

## Encoding

### JSON

```
as_json = pyesdoc.encode(e, 'json')
assert isinstance(as_json, basestring)

as_xml = pyesdoc.encode(e, 'xml')
assert isinstance(as_xml, basestring)
```