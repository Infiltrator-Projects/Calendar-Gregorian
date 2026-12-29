# Gregorian Calendar — model and historical scope

## Identity

- **Stable ID:** `gregorian`
- **Canonical provider name:** Gregorian Calendar
- **Provider kind:** calendar
- **Canonical output:** `Gregorian Calendar.so`

## Existing computational model

Resource-owned proleptic Gregorian arithmetic across the representable civil-date domain; the module formats the calculated date directly.

## Meaning and historical fidelity

**Implemented interpretation:** Gregorian civil arithmetic.

**Scope and limitations:** Before local adoption is proleptic; country-specific changeover is not modeled.

Date calculations and presentation must not be represented as evidence of historical use outside that scope. Where the maintained model does not define a date, the resource must report unsupported rather than returning a plausible alternative chronology.

## Conversion and presentation contract

Dates remain anchored to a canonical civil / Julian-day coordinate independent of the selected presentation resource. The installed calendar provider is responsible for fields, localized formatting, period starts and navigation. All these operations must agree on the supported date domain and reject out-of-range inputs explicitly. Switching presentation must not rewrite absolute timestamps or reorder underlying events.

## Evidence provenance

This description is derived from the existing Common resource definition, Calendar's model matrix and Common's historical-fidelity audit. It is not an independent historical certification.

- [Common temporal resource source](https://github.com/Infiltrator-Projects/Libraries/tree/main/resources/temporal)
- [Resource build definition](https://github.com/Infiltrator-Projects/Libraries/blob/main/resources/temporal/Makefile)
- [Chronology and time model contracts](https://github.com/Infiltrator-Projects/Calendar/blob/main/docs/MODELS.md)
- [Historical fidelity audit](https://github.com/Infiltrator-Projects/Libraries/blob/main/docs/TEMPORAL_HISTORICAL_FIDELITY.md)
- [Runtime provider contract](https://github.com/Infiltrator-Projects/Libraries/blob/main/docs/TEMPORAL_PROVIDERS.md)

## Source copy status

The initial extraction copied the model-specific implementation and required helpers into this repository. The current build uses the provider-specific implementation and authoritative Common submodule; the copy results below remain historical evidence. Its behaviour was compared with the original Common 1.19.78 provider; this adds copy-regression evidence, not a new independent historical audit. See [source provenance](../SOURCE.md) and [validation results](../VALIDATION-RESULTS.json). The original Common implementation remains in place.

## Display and dependencies

The module uses its own calculated fields for all five display formats. It uses GLib and the system C library, with no ICU build or runtime requirement. Month and era data are part of the provider. English is the fallback for calendar-specific names without a matching translation.
