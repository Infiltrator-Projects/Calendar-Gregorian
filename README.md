# Gregorian Calendar

Pope Gregory XIII’s 1582 reform brought the calendar’s spring equinox back towards its ecclesiastical date. Ten dates disappeared in the first adopting countries. Other jurisdictions changed later. An archivist must know whether a date is Old Style, New Style or a modern conversion. The arithmetic here is proleptic, so even 10 October 1582 has a result.

The InfiltratorOS calendar resource `gregorian` implements the [Gregorian Calendar reference](docs/reference/README.md). The reference covers the selected historical convention, calculations, numerical limits, worked examples, vocabulary, public interface and sources.

- [Offline reconstruction and independent testing](docs/reference/REBUILD.md)
- [Feature and evidence register](docs/reference/COVERAGE.md)
- [Illustrated reading guide](docs/GUIDE.pdf)
- [Source history](SOURCE.md)

## Build and verify

Use a native GNU/Linux C++20 toolchain with Make, Bash and binutils. The public declarations are included. No Common source checkout or third-party development library is required for a normal build or test.

```sh
make -j2
make check
make audit-authorities
make sanitise
```

The portable resource is `build/Gregorian Calendar.so`. Use `make deb` in a clean Git checkout for the portable Debian package or `make native-deb` for profile-guided compilation. The existing release workflow retains its source and Common revision identities.

## Model boundary

No jurisdiction switch, ecclesiastical computus, timezone or regional New Year override. Crossing from 1 BCE to 1 CE consumes one year. A conversion that subtracts one directly from the displayed year will fail this example.
