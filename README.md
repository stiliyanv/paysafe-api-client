# Paysafe 3D Secure API client

[![CI](https://github.com/stiliyanv/paysafe-api-client/actions/workflows/ci.yml/badge.svg)](https://github.com/stiliyanv/paysafe-api-client/actions/workflows/ci.yml)
![Java 17](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0-6DB33F)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)

A Spring Boot service that integrates the [Paysafe 3D Secure API](https://developer.paysafe.com/en/classic-apis/3ds/typical-api-calls/verify-that-the-service-is-accessible/). It exposes its own simple REST endpoints and turns each one into the matching Paysafe call: checking the service status, running a card enrollment check, authenticating a cardholder and looking up an authentication.

## How it works

```mermaid
flowchart LR
    client([Client]) -- "GET /service-status<br/>GET /testaccount/..." --> app[paysafe-api-client<br/>:8090]
    app -- "REST (RestTemplate)" --> paysafe[(Paysafe 3D Secure API<br/>mock server)]
    paysafe -- "JSON" --> app
    app -- "readable result" --> client
```

The app maps Paysafe's JSON responses to Java models (`EnrollmentCheck`, `Authentication`, `Monitor`...) and returns a human-readable result.

## Tech stack

Java 17 · Spring Boot 3.0 (Web) · RestTemplate · Maven

## Build and run

```bash
mvn clean install
java -jar target/paysafe-api-client-0.0.1-SNAPSHOT.jar
```

The app starts on `http://localhost:8090` and calls Paysafe's public mock server, so no credentials are needed.

**Configuration** (optional, via environment variables):

| Variable | Default | Purpose |
|---|---|---|
| `PAYSAFE_TEST_ACCOUNT_ID` | `1001679850` (mock account) | Account used for the test calls |

## Usage

> The APIs below are executed against a mock server: `https://private-anon-eb6f38e9ae-paysafeapi3dsecurev1.apiary-mock.com`

```
GET ==> http://localhost:8090/service-status
GET ==> http://localhost:8090/testaccount/enrollmentcheck
GET ==> http://localhost:8090/testaccount/enrollmentcheck/authentication
GET ==> http://localhost:8090/testaccount/authentication
```

#### Details

```
GET ==> http://localhost:8090/service-status
```

- Makes `GET` request to `/threedsecure/monitor` and if the service is available, it will return "3DS Service Status: READY".

```
GET ==> http://localhost:8090/testaccount/enrollmentcheck
```

- Makes `POST` request to `/threedsecure/v1/accounts/{account_id}/enrollmentchecks` using a test `account_id` and hardcoded `EnrollmentCheck` object. After that, checks if  the cardholder is enrolled in 3D Secure and returns one of the three options:
  - "Cardholder authentication available."
  - "Cardholder not enrolled in authentication."
  - "Cardholder authentication unavailable."

```
GET ==> http://localhost:8090/testaccount/enrollmentcheck/authentication
```

- Makes `POST` request to `/threedsecure/v1/accounts/{account_id}/enrollmentchecks/{enrollmentcheck_id}/authentications` using a test `account_id` and hardcoded `EnrollmentCheck` object. It returns one of the following authentication results:
  - "The cardholder successfully authenticated with their card issuer."
  - "The cardholder authentication was attempted."
  - "The cardholder failed to successfully authenticate with their card issuer."
  - "Authentication with the card issuer was unavailable."
  - "An error occurred during authentication."

```
GET ==> http://localhost:8090/testaccount/authentication
```

- Makes `GET` request to `/threedsecure/v1/accounts/{account_id}/authentications/{authentication_id}` using a test `account_id` and hardcoded `Authentication` object. If the `GET` is successful, it should return "Successfully retrieved authentication with id: 5d4db3bc-34c9-417f-a051-0d992ad9284e".

## Paysafe 3D Secure API

```
GET  ==> /threedsecure/monitor
POST ==> /threedsecure/v1/accounts/{account_id}/enrollmentchecks
GET  ==> /threedsecure/v1/accounts/{account_id}/enrollmentchecks/{enrollmentcheck_id}
POST ==> /threedsecure/v1/accounts/{account_id}/enrollmentchecks/{enrollmentcheck_id}/authentications
GET  ==> /threedsecure/v1/accounts/{account_id}/authentications/{authentication_id}
GET  ==> /threedsecure/v1/accounts/{account_id}/authentications/{authentication_id}?fields=enrollmentchecks
```
## About

Built by [Stiliyan Vasilev](https://github.com/stiliyanv). Documentation, configuration clean-up and CI were added with AI assistance (Claude).

## License

[MIT](LICENSE)
