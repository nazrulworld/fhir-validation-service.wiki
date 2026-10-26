# API Documentation

The FHIR Validation Service API validates FHIR resources (STU3, R4, R4B, R5) and manages Implementation Guides (IGs)
and custom profiles. This page is generated from the
[OpenAPI definition](https://github.com/nazrulworld/fhir-validation-service/blob/main/src/main/resources/openapi.yaml)
(API version **1.0.0**); when the two disagree, the OpenAPI file wins.

**Base URL**: `http://localhost:8880` (replace with your server). To install the service, see [[Installation Guide]].

## Conventions

- **Errors** are RFC 9457 problem documents (`application/problem+json`), see [Problem](#problem).
- **Correlation id**: every response carries an `X-Request-Id` header. Error bodies repeat it as `correlationId`.
- **FHIR version** path parameter (`{version}`): `STU3`, `R4`, `R4B` or `R5`, case-insensitive. Anything else is
  rejected with an `unsupported-fhir-version` problem.
- **Overload**: when an instance is at its admission limit, or not ready, it answers **503** with a `Retry-After`
  header.

## Authentication

API keys are sent as `Authorization: Bearer <key>`.

| Operations | Key required |
|------------|--------------|
| Upload or register an IG, include an IG, register a profile | always an **ADMIN** key (the bootstrap key is `FV_ADMIN_API_KEY`) |
| Validation and read operations | none by default; a **VALIDATE** or **ADMIN** key when `FV_AUTH_ANONYMOUS_VALIDATE=false` |
| Health and metrics | none |

When a key is required, a missing, unknown or insufficient key answers **401** (`unauthorized`) or **403**
(`forbidden`).

## Endpoints

| Method | Path | Purpose | Auth |
|--------|------|---------|------|
| GET | [`/health`](#get-health) | Detailed health report | none |
| GET | [`/health/liveness`](#get-healthliveness) | Liveness probe | none |
| GET | [`/health/readiness`](#get-healthreadiness) | Readiness probe | none |
| GET | [`/metrics`](#get-metrics) | Prometheus metrics | none |
| POST | [`/{version}/validate`](#post-versionvalidate) | Validate a FHIR resource | validate |
| POST | [`/{version}/include-ig`](#post-versioninclude-ig) | Include a stored IG in a FHIR version's validator | admin |
| POST | [`/{version}/register-profile`](#post-versionregister-profile) | Register a custom profile | admin |
| POST | [`/igs/upload`](#post-igsupload) | Upload and store an IG package | admin |
| POST | [`/igs/register`](#post-igsregister) | Fetch and store an IG package | admin |
| GET | [`/igs/{name}/{version}/dependencies`](#get-igsnameversiondependencies) | Dependencies of a stored IG package | validate |
| GET | [`/igs/{name}/{version}/conformance`](#get-igsnameversionconformance) | File listing of a stored IG package (deprecated) | validate |

---

### Health and metrics

#### GET /health

Detailed health report: database connectivity plus the readiness report. Operation id `healthApiHealth`.

| Status | Body |
|--------|------|
| 200 | [HealthResponse](#healthresponse): service is healthy |
| 503 | [HealthResponse](#healthresponse): service is unhealthy |

#### GET /health/liveness

Liveness probe: reports only that the process is alive, and never depends on the database or validators. Use it for
liveness probes. Operation id `healthApiLiveness`.

| Status | Body |
|--------|------|
| 200 | `{"status": "UP", "timestamp": 1761465600000}` (`timestamp` is int64 epoch milliseconds) |

#### GET /health/readiness

Readiness probe. **200** when this instance can serve traffic: the database is reachable, every enabled FHIR version
has a usable validator (none out of date), and the instance is not draining. Otherwise **503** with the reasons.
Use it for readiness probes and load balancer health checks. Operation id `healthApiReadiness`.

| Status | Body |
|--------|------|
| 200 | [ReadinessResponse](#readinessresponse): ready |
| 503 | [ReadinessResponse](#readinessresponse): not ready, see `reasons` |

#### GET /metrics

Prometheus metrics in the text exposition format (`text/plain`), for example `fv_validations_total`,
`fv_validation_seconds`, `fv_validation_pending` and `fv_config_revision`. Operation id `metricsApiScrape`.

---

### Validation

#### POST /{version}/validate

Validate a FHIR resource. Operation id `validationApiValidate`.

**Parameters**

| Name | In | Required | Description |
|------|----|----------|-------------|
| `version` | path | yes | FHIR version: `STU3`, `R4`, `R4B` or `R5` |
| `profile` | query | no | Comma-separated canonical URLs of profiles to validate against, in addition to `meta.profile` |

**Request body** (required): the resource, as `application/json` or `application/fhir+json`, or as
`application/xml`, `application/fhir+xml` or `text/xml`.

**Response format** follows the `Accept` header:

| `Accept` | Response body |
|----------|---------------|
| absent, `*/*` or `application/json` | [ValidationResponse](#validationresponse) |
| `application/fhir+json` | FHIR `OperationOutcome` (JSON) |
| `application/fhir+xml` or `application/xml` | FHIR `OperationOutcome` (XML) |

**Responses**

| Status | Meaning |
|--------|---------|
| 200 | Validation completed, **whether the resource is valid or not**: check `valid` or the OperationOutcome issues |
| 400 | The body is not parseable FHIR (`invalid-resource`, with `issues`), or the request is invalid |
| 406 | No acceptable response type (`not-acceptable`) |
| 413 | Body larger than `FV_HTTP_MAX_BODY_MB` (`payload-too-large`) |
| 415 | Unsupported body type (`unsupported-media-type`) |
| 500 | Internal error |
| 503 | Overloaded or not ready (`overloaded`, `not-ready`), with `Retry-After` |

**Example**

```bash
curl -X POST 'http://localhost:8880/R4/validate' \
  -H 'Content-Type: application/fhir+json' \
  --data '{"resourceType":"Patient","active":true}'
```

```json
{"valid": true, "messages": [], "fhirVersion": "R4", "appliedProfiles": []}
```

---

### Implementation Guides and profiles

These operations need an ADMIN key. A change applies globally, to every consumer of that FHIR version, on every
instance; other instances apply it within seconds.

#### POST /igs/upload

Upload and store an IG package. Operation id `igPackageApiUploadIg`.

**Request body** (required, `multipart/form-data`):

| Field | Required | Description |
|-------|----------|-------------|
| `file` | yes | The IG package archive (`.tgz`). Accepted part types: `application/octet-stream`, `application/gzip`, `application/x-gzip`, `application/x-tar`, `application/x-compressed-tar` |

**Responses**

| Status | Meaning |
|--------|---------|
| 200 | Package stored: [IgRegistrationResponse](#igregistrationresponse) |
| 400 | Invalid request or package |
| 413 | Archive too large (`package-too-large`, `payload-too-large`) |
| 422 | Unsafe archive: path traversal, too many entries, or too high an expansion ratio (`package-unsafe`) |
| 500 | Internal error |
| 503 | Overloaded (`overloaded`), with `Retry-After` |

```bash
curl -H "Authorization: Bearer $FV_ADMIN_API_KEY" \
  -F "file=@hl7.fhir.dk.core-3.4.0.tgz;type=application/gzip" \
  http://localhost:8880/igs/upload
```

#### POST /igs/register

Fetch and store an IG package, from a package registry (by `name` and `version`) or from an approved https URL
(`downloadUrl`). Downloads are limited to the hosts in `FV_PACKAGE_SOURCES`; any other host is refused
(`package-source-not-allowed`) without an outbound request. Operation id `igPackageApiRegisterIg`.

**Request body** (required, `application/json`):

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `downloadUrl` | string (uri) | | Approved https URL of the package archive |
| `name` | string | | Package name, e.g. `hl7.fhir.us.core` |
| `version` | string | `latest` | Package version |
| `includeDependency` | boolean | `true` | Also fetch the package's dependencies |

**Responses**

| Status | Meaning |
|--------|---------|
| 200 | Package stored: [IgRegistrationResponse](#igregistrationresponse) |
| 400 | Invalid request, or a source that is not allowed |
| 404 | Package not found (`package-not-found`) |
| 413 | Archive too large (`package-too-large`) |
| 422 | Unsafe archive (`package-unsafe`) |
| 500 | Internal error |
| 503 | Overloaded (`overloaded`), with `Retry-After` |

```bash
curl -H "Authorization: Bearer $FV_ADMIN_API_KEY" -H 'Content-Type: application/json' \
  --data '{"name":"hl7.fhir.us.core","version":"7.0.0"}' \
  http://localhost:8880/igs/register
```

#### POST /{version}/include-ig

Include a stored IG in the validator configuration of a FHIR version. Dependencies are resolved, and any other version
of the same package is replaced. The response confirms the committed configuration. Operation id
`validationApiIncludeIg`.

**Request body** (required, `application/json`):

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `igPackageId` | string | yes | |
| `igPackageVersion` | string | no | `latest` |

**Responses**

| Status | Meaning |
|--------|---------|
| 200 | IG included: [IncludeResponse](#includeresponse) |
| 400 | Invalid request |
| 404 | Package not stored |
| 500 | Internal error |
| 503 | Overloaded (`overloaded`), with `Retry-After` |

```bash
curl -H "Authorization: Bearer $FV_ADMIN_API_KEY" -H 'Content-Type: application/json' \
  --data '{"igPackageId":"hl7.fhir.dk.core","igPackageVersion":"3.4.0"}' \
  http://localhost:8880/R4/include-ig
```

#### POST /{version}/register-profile

Register a custom profile (StructureDefinition) for a FHIR version. Operation id `profileApiRegisterProfile`.

**Request body** (required, `application/json`): the StructureDefinition; `url` (uri) is required.

**Responses**

| Status | Meaning |
|--------|---------|
| 200 | Profile registered: `{"status": "success", "profileUrl": "<uri>", "revision": <int64>}` |
| 400 | Invalid request or profile |
| 500 | Internal error |
| 503 | Overloaded (`overloaded`), with `Retry-After` |

```bash
curl -H "Authorization: Bearer $FV_ADMIN_API_KEY" -H 'Content-Type: application/json' \
  --data @my-profile.json http://localhost:8880/R4/register-profile
```

#### GET /igs/{name}/{version}/dependencies

Declared dependencies of a stored IG package. Operation id `igPackageApiGetDependenciesGraph`.

| Status | Body |
|--------|------|
| 200 | `{"name": "<package>", "version": "<version>", "dependencies": ["<string>", ...]}` |
| 404 | Package not stored |
| 500 | Internal error |

#### GET /igs/{name}/{version}/conformance

> **Deprecated.** Despite its path, this is not a conformance report: it lists the files in a stored IG package.

Operation id `igPackageApiGenerateConformanceReport`.

| Status | Body |
|--------|------|
| 200 | `{"name": "<package>", "version": "<version>", "files": ["<string>", ...]}` |
| 404 | Package not stored |
| 500 | Internal error |

---

## Schemas

### ValidationResponse

| Field | Type | Description |
|-------|------|-------------|
| `valid` | boolean | Whether the resource passed validation |
| `messages` | array of [ValidationMessage](#validationmessage) | Issues found |
| `fhirVersion` | string | FHIR version used |
| `appliedProfiles` | array of string | Canonical URLs of the profiles applied |

### ValidationMessage

| Field | Type | Description |
|-------|------|-------------|
| `severity` | string | `FATAL`, `ERROR`, `WARNING` or `INFORMATION` |
| `location` | string | Where in the resource |
| `message` | string | Description of the issue |

### IncludeResponse

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | `success` |
| `fhirVersion` | string | FHIR version whose configuration changed |
| `revision` | int64 | Committed configuration revision |
| `included` | array of string | Packages included |
| `resolved` | array of string | Packages resolved as dependencies |
| `warnings` | array of string | Warnings, if any |

### IgRegistrationResponse

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | `success` |
| `name` | string | Package name |
| `version` | string | Package version |

### HealthResponse

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | `UP` or `DOWN` |
| `timestamp` | int64 | Epoch milliseconds |
| `postgres.status` | string | `UP` or `DOWN` |
| `postgres.responseTime` | int64 | Database round trip |
| `postgres.error` | string | Present when the database is unreachable |
| `readiness` | [ReadinessResponse](#readinessresponse) | The readiness report |

### ReadinessResponse

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | `UP` or `DOWN` |
| `timestamp` | int64 | Epoch milliseconds |
| `versions` | object | State per FHIR version (`ACTIVE`, `BUILDING`, `STALE`, `ABSENT`), with revisions and packages |
| `reasons` | array of string | Why the instance is not ready |

### Problem

RFC 9457 problem details, media type `application/problem+json`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string (uri) | yes | Stable problem type, see below |
| `title` | string | yes | Short summary |
| `status` | integer | yes | HTTP status code |
| `detail` | string | no | Curated, safe text; never exception messages, class names or stack traces |
| `correlationId` | string | yes | Same as the `X-Request-Id` response header |
| `issues` | array of [ValidationMessage](#validationmessage) | no | Present only for type `invalid-resource` |

```json
{
  "type": "https://nazrulworld.github.io/fhir-validation-service/problems/package-not-found",
  "title": "Package not found",
  "status": 404,
  "correlationId": "3f1c2a9e-5b7d-4e2a-9c1f-8d6b0a4e7c21"
}
```

Problem types: `invalid-request`, `invalid-resource`, `unsupported-fhir-version`, `unauthorized`, `forbidden`,
`not-found`, `package-not-found`, `package-source-not-allowed`, `package-too-large`, `package-unsafe`,
`unsupported-media-type`, `not-acceptable`, `payload-too-large`, `overloaded`, `not-ready`, `internal-error`.
