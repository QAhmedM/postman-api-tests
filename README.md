# Postman API Tests

[![API Tests](https://github.com/QAhmedM/postman-api-tests/actions/workflows/api-tests.yml/badge.svg)](https://github.com/QAhmedM/postman-api-tests/actions/workflows/api-tests.yml)

A Postman collection with API tests for a hotel booking API, run with Newman in GitHub Actions on every push.

## About

Prepared by Ahmed Muminović, Senior QA Engineer with 5+ years in manual, API and mobile testing.
[Upwork profile](https://www.upwork.com/freelancers/ahmedmuminovic) | [Manual QA samples](https://github.com/QAhmedM/manual-qa-samples) | [Playwright project](https://github.com/QAhmedM/playwright-qa-portfolio)

Built with Claude as an assistant, and reviewed and run by me.

## What is tested

[Restful Booker](https://restful-booker.herokuapp.com), a public practice API for hotel bookings. The collection has 17 requests in four folders.

| Folder | Requests | What is checked |
|---|---|---|
| 1. Health check | Ping | The API is up |
| 2. Authentication | Create token, wrong password | A token is returned for valid credentials, and none for a wrong password |
| 3. Booking lifecycle | Create, get, find by name, find by date, update, partial update, delete | One booking is created, read, changed and deleted. Updates and deletes without a token are refused with 403, and change nothing |
| 4. Invalid input | Unknown ID, missing names, text as price, check-out before check-in | How the API handles wrong data |

## Defects found

Tests named "KNOWN DEFECT" describe the correct behaviour. They are skipped while the defect exists, so the run stays green, and they run again as soon as the API is fixed.

| Request | Expected | Actual |
|---|---|---|
| Create booking with check-out before check-in | 400 Bad Request | 200 OK, and the booking is created |
| Create booking with text as price | 400 Bad Request | 200 OK, and the booking is created with the price `null` |
| Create booking without names | 400 Bad Request | 500 Internal Server Error |
| Create token with a wrong password | 401 Unauthorized | 200 OK with the reason "Bad credentials" |
| Find bookings by check-in date | A booking that checks in on the filter date is included, as the documentation says ("greater than or equal") | Only bookings that check in after that date are returned |

Remark, not a defect: a successful delete returns 201 Created. The API documentation specifies it, so the test accepts it.

The first defect has a counterpart in my [manual QA sample](https://github.com/QAhmedM/manual-qa-samples): on a related booking website, a check-out date before the check-in date gives a negative price (BUG-08).

## Design choices

- **Chained requests:** the token and the booking ID are saved in collection variables and reused by the next requests.
- **Unique test data:** every run creates a booking with a unique first name, so it finds only its own data.
- **Schema validation:** the booking is checked against a JSON schema, not only field by field.
- **Clean up:** the lifecycle deletes its booking, and bookings that should never have been created are deleted in the test script.
- **Negative checks verify the data:** after a refused update, the next request checks that nothing changed.

## How to run it

In Postman: import `restful-booker.postman_collection.json` and run the collection. The folders must run in order.

From the command line, with Node.js 20 or newer:

```
npm ci
npm test
```

`npm test` runs the collection with Newman and writes an HTML report to `newman/report.html`. In CI, the report is uploaded as the `newman-report` artifact of each run.
