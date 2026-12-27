# REST Countries for RESTgym

The integration of REST Countries in [RESTgym](https://github.com/restgym/restgym). It is a Git submodule of RESTgym (`apis/restcountries/`) and does not work on its own.

## The API

Information about the countries of the world (e.g., capital, currencies, languages and borders), in two versions (`v1` and `v2`).

- **Version:** 2.0.5 (commit `52611ec`)
- **Original repository:** https://github.com/apilayer/restcountries
- **License:** MPL-2.0
- **Domain:** Open data
- **Technology:** Java 8, RESTEasy 3.1.4, Jetty 9.2.2
- **Original specification:** OpenAPI 3.0, written by the authors of the WebFuzzing Dataset
- **Operations:** 22
- **Authentication:** None
- **External services:** None

## How RESTgym runs it

The API runs on port 8080. The countries are in two JSON files of the API, and all the operations are read-only. Nothing else runs in the container.

## Changes to the API

None. `restcountries-api.war` is built from the code of the original repository, without changes. RESTgym runs it with Jetty 9.2.2 (`jetty-runner-9.2.2.v20140723.jar`), the server and version that the original repository uses.

## Specifications

| Folder in `specifications/` | Content | Operations |
|---|---|---|
| `original/` | As provided by the WebFuzzing Dataset, unchanged | 22 |
| `standardized/` | The original adapted to RESTgym, given to the tools by default | 22 |

### Original

OpenAPI 3.0 in YAML. The original repository has no specification: this one was written by the authors of the WebFuzzing Dataset, and does not describe the content of the responses.

Source: https://github.com/WebFuzzing/Dataset/blob/915859080da033fc36feae54bab3ad4a7b04e872/jdk_8_maven/cs/rest/original/restcountries/src/main/resources/static/openapi.yaml.

### Standardized

Changes from the original:

- **Base path:** `/rest` is moved from the server URL into each path (e.g., `/rest/v2/all`), since some tools do not handle base paths.

There is no corrected specification, since no semantic errors were found.

## Known behavior

These behaviors come from the original API, and RESTgym keeps them:

- `codes` (in `GET /rest/v1/alpha` and `GET /rest/v2/alpha`) and `fields` are lists separated by semicolons. The specification does not state it.
- `GET /rest/v1/alpha` and `GET /rest/v2/alpha` answer 200 with a `null` in the list for a code that does not exist.
- `POST /rest/contribute` would send a payment to Stripe. It is not in the specification, and cannot work in the container, which has no internet access.

## Changes since RESTgym 2

- **Code of the API:** it is that of the original application, compiled from its repository and run with Jetty. RESTgym 2 used an adaptation to Spring Boot, so the code coverage is not comparable.

The specification has the same operations.

The results of this API in RESTgym 3 are not comparable with those in RESTgym 2.

Other changes, common to all the APIs, are in [the list of the APIs of RESTgym](https://github.com/restgym/restgym/blob/main/apis/README.md#changes-since-restgym-2).
