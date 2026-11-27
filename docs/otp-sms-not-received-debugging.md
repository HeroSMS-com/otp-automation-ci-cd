# SMS OTP Not Received in Tests: A Debugging Checklist for E2E and CI

Your end-to-end test types a phone number, clicks "Send code" and waits until it times out. An SMS OTP not received in testing is a frequent reason a sign-up or login job goes red in CI, and the cause is usually in configuration you control. This checklist covers the causes of a verification code not received in automation, roughly most likely first, with a check and a fix for each. After the nine items, a HeroSMS section shows how the API reports waiting, received and cancelled activations, so a failing test names its cause.

Use it only on apps you own or are authorized to test. Checked on 25 November 2026 against the linked docs and the HeroSMS OpenAPI spec (`hero-sms.com/docs/v1/openapi.json`), without an API key or purchase.

## First, find where the code stopped

An OTP passes through three hops, each with its own log:

1. **App to SMS provider:** the app log and the "send code" response (items 1, 2, 5 and 6).
2. **Provider to carrier:** the provider's message status and error code (items 3 and 4).
3. **Number to test:** what reached the number, for example HeroSMS `getStatus` or `getAllSms` (items 7 to 9).

Start at the last hop that saw the message.

## SMS OTP not received: the checklist

| # | Cause | Check | Fix |
|---|---|---|---|
| 1 | [Number not in E.164](#1-number-format-and-e164) | The string sent to the provider | Normalize to `+<country code><number>` |
| 2 | [Rate limit or resend cooldown](#2-rate-limits-and-resend-cooldowns) | The "send code" response | One send per test; reset counters |
| 3 | [Sender ID or geo rules](#3-sender-id-and-country-rules) | Delivery status per country | Supported sender type; enabled destination |
| 4 | [Carrier filtering or registration](#4-carrier-filtering-and-registration) | Provider error code | Register; keep the template text exact |
| 5 | [Number already known to your app](#5-the-number-already-has-history) | Users table, provider logs | Clean up in teardown; take another number |
| 6 | [Sandbox or test numbers](#6-sandboxes-and-test-numbers-that-intercept-delivery) | CI credentials and auth settings | Live settings for the real-SMS job |
| 7 | [Timeout too short](#7-timeouts-that-are-too-short) | Test duration vs. SMS arrival | Minutes, capped at the number's expiry |
| 8 | [Parser missed the code](#8-the-code-arrived-but-the-parser-missed-it) | Raw SMS text | Length-anchored, Unicode-aware pattern |
| 9 | [Webhook doesn't reach the runner](#9-webhook-and-polling-misconfiguration) | Polling status vs. webhook log | Fix the URL or tunnel; answer 200 fast |

## 1. Number format and E.164

E.164 is a `+`, the country code and the national number, 15 digits at most, as in `+14155552671` ([Twilio: What is E.164?](https://www.twilio.com/docs/glossary/what-e164)). HeroSMS's `getNumberV2` returns `phoneNumber` without the `+`, so add it for a single-field input. If the UI has a country dropdown, typing the full number into the national field doubles the country code; `getNumberV2` also returns `countryPhoneCode`, so strip it first. Watch for a national trunk `0` after the country code. Normalize in one place with `phonenumbers` (Python) or `libphonenumber-js` (Node), and log the final string.

## 2. Rate limits and resend cooldowns

The UI says "Code sent", but the backend skipped the send.

- Firebase Authentication allows 150 verification requests per IP address per hour and 50 verification SMS per IP address per minute, plus a per-number limit it doesn't publish ([Firebase Auth limits](https://firebase.google.com/docs/auth/limits)). Self-hosted runners behind one NAT share that IP.
- Twilio Verify returns error 60203 after more than 5 send attempts on one verification, which expires after 10 minutes ([Twilio error 60203](https://www.twilio.com/docs/api/errors/60203)).
- Your own cooldowns and per-number counters are a common silent stop.

Fix: one send per test, an assertion on its response, and a test-only hook that resets counters.

## 3. Sender ID and country rules

The request is accepted, then delivery fails for one country only.

- Alphanumeric sender IDs are not available in the United States or Canada, and some countries require registration ([Twilio: alphanumeric sender IDs](https://www.twilio.com/docs/numbers-and-senders/alphanumeric-senders)).
- The AWS End User Messaging SMS country table lists sender IDs as unsupported in the US, Canada and Brazil, and as "Registration required" in the UK, India, Indonesia, Vietnam and Turkey, among others. In Singapore and Ireland, unregistered sender IDs are replaced with the label "Likely Scam" ([AWS supported countries](https://docs.aws.amazon.com/sms-voice/latest/userguide/phone-numbers-sms-by-country.html)).
- New Twilio accounts send only to their signup country until you enable more destinations in Geo Permissions; otherwise you get error 21408 ([Twilio error 21408](https://www.twilio.com/docs/api/errors/21408)).

Check them before adding a country.

## 4. Carrier filtering and registration

- Error 30007 means the message was filtered by Twilio or the carrier ([Twilio error 30007](https://www.twilio.com/docs/api/errors/30007)).
- Error 30034 means a US message came from a +1 10DLC number without an approved A2P 10DLC campaign ([Twilio error 30034](https://www.twilio.com/docs/api/errors/30034)).
- In India, local routes need your use case and templates registered with TRAI through a DLT portal ([AWS: India sender ID registration](https://docs.aws.amazon.com/sms-voice/latest/userguide/registrations-sms-senderid-india.html)). Carriers reject a message that doesn't match its template exactly: the check is case-sensitive, look-alike characters such as curly quotes fail it, and so does a variable over 30 characters ([AWS: template matching issues](https://docs.aws.amazon.com/sms-voice/latest/userguide/registrations-sms-senderid-india-template-issues.html)).

This hits tests: a `[STAGING]` prefix or a different app name in test builds turns a registered template into an unregistered one. Keep test SMS text identical to production.

## 5. The number already has history

Phone numbers get reassigned, and test runs reuse them. If a user with the same number survived an earlier run, sign-up takes the "already registered" branch and may send nothing. Per-number counters may still be active, and Twilio Verify's Fraud Guard can block a prefix for 12 hours with error 60410 ([Twilio error 60410](https://www.twilio.com/docs/api/errors/60410)).

Delete test users and their phone records in teardown. When one number keeps failing, take another: HeroSMS's `getNumberV2` accepts `phoneException` (up to 20 number prefixes to skip), and its REST API has `POST /activations/{activationId}/replace`.

## 6. Sandboxes and test numbers that intercept delivery

Test modes stop real SMS quietly:

- Firebase sends no SMS to the fictional numbers you register for development; you can register up to 10 ([Firebase phone auth](https://firebase.google.com/docs/auth/web/phone-auth)).
- Twilio test credentials never connect to real phone numbers, and Verify isn't among the resources they support ([Twilio test credentials](https://www.twilio.com/docs/iam/test-credentials)).
- New Amazon SNS accounts start in a sandbox that sends only to verified numbers; you can verify up to 10 ([Amazon SNS SMS sandbox](https://docs.aws.amazon.com/sns/latest/dg/sns-sms-sandbox.html)).
- Your backend may have a staging switch that only logs codes.

Keep fictional numbers for fast UI tests; make the real-SMS job check at startup that live settings are active.

## 7. Timeouts that are too short

Playwright's default test timeout is 30 seconds ([Playwright timeouts](https://playwright.dev/docs/test-timeouts)), and international SMS can take longer. Budget minutes for the SMS wait, raise the test timeout to match, and cap the wait at the number's expiry.

## 8. The code arrived, but the parser missed it

Common misses: a pattern for six adjacent ASCII digits applied to `482 913` or `482-913`; Arabic-Indic `٤٨٢٩١٣` or fullwidth `４８２９１３` digits; and a pattern that takes the first number in the text, such as a date. Anchor on your code length:

```python
# extract_code.py: standard library only
import re
import unicodedata

SEP = r"[ .\-‐-―]"  # space, dot, hyphens, dashes


def extract_code(text: str, length: int = 6) -> str:
    text = unicodedata.normalize("NFKC", text)  # fullwidth digits -> ASCII, NBSP -> space
    # Python's \d matches any Unicode decimal digit (Arabic-Indic, etc.)
    body = rf"\d(?:{SEP}?\d){{{length - 1}}}"
    pattern = re.compile(rf"(?<!\d)(?<!\d{SEP})({body})(?!{SEP}?\d)")
    found = {
        "".join(str(unicodedata.decimal(ch)) for ch in m.group(1) if ch.isdecimal())
        for m in pattern.finditer(text)
    }
    if len(found) != 1:
        raise ValueError(f"expected one {length}-digit code, found {sorted(found)}")
    return found.pop()
```

It allows one separator between digits, skips longer runs such as phone numbers and dates, and fails loudly on zero or several candidates. In JavaScript, `\d` matches only `0-9`, so a port needs `/\p{Nd}/u`.

## 9. Webhook and polling misconfiguration

If polling shows the SMS but your handler never fired, the path to your runner is the problem. From the HeroSMS spec:

- Up to three URLs are set in the account's personal information, not per request, so every parallel job sees every event. Route by `activationId` and answer 200 to all.
- Calls are JSON `POST` requests to HTTPS URLs with a 3-second response timeout. Anything but a 200 is retried at least 7 times, 20 to 30 seconds apart, so make the handler idempotent.
- Calls come from `84.32.223.53` and `185.138.88.87`.
- `code` and `text` are nullable; keep your own parser as a fallback.

A CI runner usually isn't reachable from the internet; without a tunnel, poll.

## HeroSMS: waiting, received and cancelled states

The handler API is `https://hero-sms.com/stubs/handler_api.php`: GET requests with `action` and `api_key` in the query (a missing key gets HTTP 422). `getNumberV2` takes `service` and `country` and returns JSON with `activationId`, `phoneNumber`, `countryPhoneCode` and `activationEndTime`, or the bare string `NO_NUMBERS`. For your own app, use service `ot` ("Any other" in `getServicesList`); country IDs come from `getCountries`.

| `getStatus` answer | Meaning in the spec | Test action |
|---|---|---|
| `STATUS_WAIT_CODE` | Waiting for an SMS | Keep polling |
| `STATUS_WAIT_RESEND` | Waiting for SMS to be resent | Keep polling |
| `STATUS_WAIT_RETRY:<code>` | Waiting for the code clarification | Keep polling |
| `STATUS_OK:<code>` | Code received | Use the code, then finish |
| `STATUS_CANCEL` | Activation canceled | Fail with that reason |

Errors are JSON with a `title` and an HTTP error status, such as `BAD_KEY` (401), `NO_BALANCE` (402), `CHANNELS_LIMIT` (403) or `SERVER_ERROR` (500). To close an activation:

- Call `finishActivation`, or `setStatus` with `status=6`, after the code arrives.
- Call `cancelActivation`, or `setStatus` with `status=8` ("return money" in the spec), when the test gives up. HTTP 409 can refuse it: `EARLY_CANCEL_DENIED` (a minimum activation time, 120 seconds in the docs' example), `OTP_RECEIVED` and `NEW_OTP_RECEIVED` (finish instead), `ACTIVATION_NOT_ACTIVE` or `FREE_CANCELLATION_EXPIRED`.
- Use `setStatus` with `status=3` to wait for another SMS on the same number when your app resends.

HeroSMS says the activation window is up to 20 minutes and, if no code arrives in time, the funds return to your balance automatically. Take the deadline from `activationEndTime` rather than hardcoding it.

```python
# herosms_otp.py (pip install requests); extract_code() is from item 8
import os
import time
from datetime import datetime

import requests

from extract_code import extract_code

API = "https://hero-sms.com/stubs/handler_api.php"


def call(action, **params):
    params.update(action=action, api_key=os.environ["HEROSMS_API_KEY"])
    try:
        r = requests.get(API, params=params, timeout=20)
    except requests.RequestException as exc:
        # the exception text holds the URL with the key
        raise RuntimeError(f"{action}: {type(exc).__name__}") from None
    if r.status_code >= 400:  # JSON error, e.g. {"title": "NO_BALANCE", ...}
        raise RuntimeError(f"{action}: HTTP {r.status_code} {r.text[:200]}")
    return r


def plain(r):
    return r.text.strip().strip('"')  # string answers may come quoted


def buy_number(country, service="ot"):
    r = call("getNumberV2", service=service, country=country)
    if not plain(r).startswith("{"):
        raise RuntimeError(f"getNumberV2: {plain(r)}")  # e.g. NO_NUMBERS
    a = r.json()
    ends = datetime.fromisoformat(a["activationEndTime"]).timestamp()
    return str(a["activationId"]), f"+{a['phoneNumber']}", ends


def wait_for_code(activation_id, ends, budget=300, every=5, length=6):
    deadline = min(time.time() + budget, ends)
    while time.time() < deadline:
        status = plain(call("getStatus", id=activation_id))
        if status.startswith("STATUS_OK"):
            code = status.partition(":")[2]
            if not code:  # the spec adds the code only "if available"
                r = call("getStatusV2", id=activation_id)
                if not plain(r).startswith("{"):  # e.g. STATUS_CANCEL
                    raise RuntimeError(f"getStatusV2: {plain(r)}")
                code = extract_code((r.json().get("data") or {}).get("text") or "", length)
            return code
        if status == "STATUS_CANCEL":
            raise RuntimeError(f"activation {activation_id} was cancelled")
        time.sleep(every)  # STATUS_WAIT_CODE, _WAIT_RESEND, _WAIT_RETRY:<code>
    raise TimeoutError(f"no SMS for activation {activation_id} in time")


def close(activation_id, received):
    action = "finishActivation" if received else "cancelActivation"
    try:
        call(action, id=activation_id)
    except RuntimeError as exc:
        # 409: EARLY_CANCEL_DENIED, OTP_RECEIVED, ACTIVATION_NOT_ACTIVE, ...
        print(f"{action} skipped: {exc}")
```

In a test: `buy_number()`, trigger the SMS, `wait_for_code()`, then `close()` in a `finally` block (`received=True` if a code arrived). If the code looks wrong, check `data.text` from `getStatusV2`. The calls were tested offline against the spec's response examples, not live activations.

## Next step

To run the real-SMS job, create an API key and check [HeroSMS virtual numbers in the countries you serve](https://hero-sms.com/country?utm_source=gh&utm_medium=otpauto&utm_campaign=27112026). HeroSMS says it covers 180+ countries and 700+ services. See the [README walkthrough from polling to webhooks](../README.md#automating-sms-verification-in-e2e-tests-from-polling-to-webhooks).
