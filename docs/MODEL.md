# Gregorian Calendar · model

[Complete reference](reference/README.md) · [Rebuild and test](reference/REBUILD.md) · [Coverage register](reference/COVERAGE.md)

Pope Gregory XIII’s 1582 reform brought the calendar’s spring equinox back towards its ecclesiastical date. Ten dates disappeared in the first adopting countries. Other jurisdictions changed later. An archivist must know whether a date is Old Style, New Style or a modern conversion. The arithmetic here is proleptic, so even 10 October 1582 has a result.

Use the Gregorian construction in the arithmetic chapter. For astronomical year Y, return year Y and auxiliary 1 if Y is positive. Otherwise return 1−Y and auxiliary 0. Undo that transformation before adding years. The date field has no zero year. Count February in the astronomical year, including astronomical zero.
