# FamPay Security Engineer Intern Hiring CTF

**Event:** FamPay hiring challenge (ctf.fampay.co)
**Dates:** 11 to 12 July 2026
**Result:** 6 of 6 challenges solved, 1850 points
**Categories:** Static Analysis, Firebase, Dynamic Analysis, Web, Cloud

## Overview

FamPay gave candidates for its Security Engineer Intern role a CTF of six challenges built around one Android APK, a Firebase backend, a signed API endpoint, a JWT protected web application and a public cloud instance. I solved all six across the 11th and 12th of July 2026, and the scoreboard below shows the order in which they fell. Everything in this write-up was done inside the isolated environments FamPay provided for the event. Flags, tokens, credentials and per-player values are redacted throughout.

A public write-up of this same challenge set exists (<link to the original write-up>), and my route through most of the challenges was similar to the one it describes, since the hints point quite directly at the intended weakness. This document therefore concentrates on the reasoning behind each step, and on the two places where my tooling differed (covered in the next section).

## Scoreboard

![FamPay CTF scoreboard showing six solves for 1850 points](../../Assets/FamPay-Security-Engineer-CTF/scoreboard.png)

| Challenge | Category | Points | Solved |
|---|---|---|---|
| 01 The Library | Static Analysis | 100 | 11 July, 9:25 AM |
| 02 The Database | Firebase | 200 | 11 July, 11:13 AM |
| 03 The Vault | Firebase | 300 | 11 July, 11:24 AM |
| 04 The Endpoint | Dynamic Analysis | 400 | 11 July, 3:15 PM |
| 05 The Vault Door | Web | 350 | 12 July, 6:44 AM |
| 06 The Cloud | Cloud | 500 | 12 July, 8:26 AM |

## Where my tooling differed

For decompiling the APK I used apktool. It decodes the manifest and resources (which is where the Firebase configuration lives) and produces smali for the app code, so I followed the calls into Firebase by reading smali instead of the Java that jadx would have given me. The cost is a slower read of the app logic, though the calls I needed (anonymous sign-in, the App Check provider and the signing call) are short enough that smali was manageable.

For the native library, `libfam.so`, I used Ghidra instead of reading raw disassembly. The decompiler view made the byte-array decoding behind the App Check debug token and the signing routine behind the endpoint challenge considerably easier to follow, since I could read each function as pseudo-C and check my understanding of it against the disassembly where something looked odd.

## [01] The Library (Static Analysis, 100)

The challenge ships as a single APK, so my first step was to decode it with apktool and read the manifest and resources before running anything. The native libraries sat under `lib/arm64-v8a/` and `lib/x86_64/` as `libfam.so`, and the exported JNI names already described the Android side of the whole event: `getSecretFromNative`, `computeSignature`, `getDebugToken` and `getUsernames`. I took those four names as a map of the challenges to come.

Since the challenge was called The Library and the first export was named after a secret, I ran `strings` on the library and filtered for the flag format.

```bash
apktool d fam-ctf.apk -o fam-ctf-decoded
strings fam-ctf-decoded/lib/arm64-v8a/libfam.so | grep -E 'FAM\{|getSecretFromNative'
```

The flag was sitting in the library as a plain string next to the JNI symbol that returns it.

```text
FAM{redacted}
```

A string compiled into a native library is still readable data, and compiling it into C++ only changes where `strings` has to look.

## [02] The Database (Firebase, 200)

The hint said identity is optional, which read to me as anonymous authentication. The decoded app confirmed it, since the code signs in anonymously and then reads a `flag` node from a Realtime Database. The database URL, API key and project ID were all in `res/values/strings.xml`.

My first request went to the database without any credentials, to see what the rules would say.

```bash
curl 'https://fam-ctf-default-rtdb.asia-southeast1.firebasedatabase.app/flag.json'
```

The reply was `Permission denied`, so the rules require an authenticated user. Anonymous sign-in counts as an authenticated user, and the API key in the app is enough to create one through the Identity Toolkit API.

```bash
curl -X POST 'https://identitytoolkit.googleapis.com/v1/accounts:signUp?key=<api-key>' \
  -H 'Content-Type: application/json' \
  -d '{"returnSecureToken":true}'
```

The response contained an `idToken`, and repeating the database request with `?auth=<idToken>` returned the flag.

```text
FAM{redacted}
```

If a rule says that any signed-in user may read a path, anyone on the internet can become a signed-in user with one POST request.

## [03] The Vault (Firebase, 300)

The hint for this one said the token was hiding in plain sight, and the app code showed what that meant. Before reading Firestore, the app installs a debug App Check provider whose token comes from the native `getDebugToken()` function, and then it fetches the document `flags/flag3`.

I tried the anonymous token from the previous challenge against Firestore first, which returned a 403 `PERMISSION_DENIED`. That told me Firestore was checking App Check on top of authentication, so I needed the debug token the app was using.

In Ghidra, `getDebugToken()` builds a 36 character string by XORing a 36 byte ciphertext in `.rodata` against a repeating 19 byte key, with a further constant `0xaa` applied on top. I reproduced the decoding offline to get the token (redacted here as `<debug token>`).

The app's own provider exchanges that token with Firebase, so I made the same exchange myself.

```bash
curl -X POST \
  'https://firebaseappcheck.googleapis.com/v1/projects/<project-number>/apps/<app-id>:exchangeDebugToken' \
  -H 'Content-Type: application/json' \
  -H 'X-Goog-Api-Key: <api-key>' \
  -d '{"debug_token":"<debug token>"}'
```

With the resulting App Check token in the `X-Firebase-AppCheck` header and the anonymous ID token as a bearer token, the document opened.

```bash
curl 'https://firestore.googleapis.com/v1/projects/fam-ctf/databases/(default)/documents/flags/flag3' \
  -H 'Authorization: Bearer <idToken>' \
  -H 'X-Firebase-AppCheck: <app-check-token>'
```

```text
FAM{redacted}
```

A debug token shipped inside a production client works as a credential that anyone who unpacks the APK can use, so it cannot be counted as a control.

## [04] The Endpoint (Dynamic Analysis, 400)

The hint was that only admin has clearance, and the target was `POST /api/check` on `ctf.fampay.co`, which expects a JSON body with a username and an `X-Signature` header. The app lets the player pick a username from a spinner, and `getUsernames()` returns a list of decoys (guest, player1, h4x0r, anonymous and n00b) that contains no admin. Since the app signs requests with the native `computeSignature` function, I needed to understand that function before I could send a request for a username the app would never offer.

I ported the signing routine to Python from the Ghidra decompilation. A request for `guest` verified correctly and failed at authorization with `access denied`, which was useful since it showed that my port produced valid signatures and that the server checks the user separately from the signature. A request for `admin` signed with the same port failed with `X-Signature verification failed`.

A valid port that fails for one username meant the native routine itself treats admin differently, so I went back to it in Ghidra. It contains a branch that fires when the hash of the request equals one specific value, and in that branch it XORs the hash state with `0xdeadbeefcafebabe` before finishing. In effect the app signs every normal request correctly and deliberately corrupts the signature for the admin request. The server expects the correct value, so I removed that branch from my port and signed the admin body again.

```bash
curl -X POST 'https://ctf.fampay.co/api/check' \
  -H 'Content-Type: application/json' \
  -H 'X-Signature: <signature>' \
  -d '{"username":"admin"}'
```

The response welcomed admin and returned the flag.

```text
FAM{redacted}
```

A client side signature only protects integrity when the attacker cannot read and rewrite the signer, which is not the case for code running on the attacker's own device.

## [05] The Vault Door (Web, 350)

This challenge moved to the web, to an application called NexaVault at `/famctf/`. The brief said only administrators can open the vault and that the player is given the ability to register an account, so I registered one and looked at what the application handed back.

The session was a cookie named `nx_access` holding a JWT. The header declared `HS256` and the payload carried a `role` claim set to `user`. The admin area at `/famctf/admin` answered my token with a 403, so the target was clear: change `role` to `admin`. An HS256 token cannot be re-signed without the secret key, which I did not have, so I looked at how the server decided to verify the token instead.

If the server follows the `alg` value in the header, then the header lets me choose the verification method. I built an unsigned token with `alg` set to `none` and `role` set to `admin`, using the compact form of `base64url(header).base64url(payload).` with the trailing dot and an empty signature. Setting that token as the `nx_access` cookie and requesting `/famctf/admin` opened the vault.

```text
FAM{redacted}
```

The server must fix the accepted algorithm on its own side, since a token that picks its own verification method gives the attacker control of the check.

## [06] The Cloud (Cloud, 500)

The last challenge left the app behind for a public EC2 instance. The brief described an internal DevOps monitoring dashboard deployed with debug endpoints enabled, a bucket holding sensitive configuration, and a hint that the instance knows who it is. That last line pointed me at the instance metadata service.

The dashboard (NexOps) listed its own endpoints: `/status`, `/metrics/system`, `/metrics/config`, `/metrics/endpoints` and `/internal/webhook`. The `/metrics/config` output was the most useful, since it showed that debug endpoints were on and metrics authentication was off, named the metadata service as the identity provider, and gave the storage backend: the bucket `fam-ctf-cloud-challenge` in `ap-south-1` with a per-player prefix (`players/<my player id>`), accessed through the instance role.

The `/internal/webhook` endpoint returned a usage message when called without a target. It fetches a URL passed as a `url` parameter and only allows internal AWS endpoints (`169.254.x.x` and `*.amazonaws.com`), which made it a server side request forgery primitive with its allowlist printed on the box.

Pointing it at the metadata IP directly was refused with a message saying direct access to internal ranges is not allowed and that the instance has a name. AWS also serves metadata under the hostname `instance-data`, and that form got past the filter. The instance enforces IMDSv2, which needs a session token obtained with a PUT request carrying a TTL header. The webhook forwards the method and headers I give it, so the token request was one more call through the SSRF.

```bash
curl -X PUT 'http://<instance>/internal/webhook?url=http://instance-data/latest/api/token' \
  -H 'X-aws-ec2-metadata-token-ttl-seconds: 21600'
```

With that token in the `X-aws-ec2-metadata-token` header, I listed the role name under `iam/security-credentials/` and then fetched the role's temporary credentials. From my own machine those credentials could list the player prefix and showed a `flag.txt`, but reading the object returned `AccessDenied` because of an explicit deny in the bucket policy, which restricts access to requests coming from inside the VPC.

The listing worked from outside and the read did not, so the read had to originate from the instance. I generated a presigned GET URL for the object using the role credentials and passed that URL to `/internal/webhook`. The server fetched it from inside the VPC and returned the contents.

```text
FAM{redacted}
```

IMDSv2 protects against simple SSRF, though it does not help once the vulnerable service lets the attacker choose the HTTP method and headers. The VPC condition on the bucket policy fails in the same way, since the vulnerable server is inside the VPC and will make the request for anyone who asks.

## Common thread

The six challenges look unrelated on the surface (a native library, a Realtime Database, App Check, a signed API, a JWT session and an EC2 instance), though each one resolved by asking what the system already trusts and whether I could become that. The native library trusted its own obscurity, Firebase trusted any authenticated identity (anonymous included), Firestore trusted a debug token that ships in the client, the endpoint trusted a signer that I could rewrite, NexaVault trusted the token header to choose its own verification, and the cloud instance trusted a debug webhook to reach internal AWS services on behalf of anyone.

| Challenge | Weakness | Fix |
|---|---|---|
| 01 | Secret stored as a plain string in a native library | Keep secrets server side and treat anything in the client as public |
| 02 | Database rules that accept anonymous users | Scope rules to specific users or claims instead of any signed-in user |
| 03 | App Check debug token embedded in the production client | Use real attestation providers in release builds and register debug tokens only for development |
| 04 | Authorization decided by a client side signature | Enforce authorization on the server and treat the signature as integrity only |
| 05 | JWT accepted with `alg` set to `none` | Pin the accepted algorithm and key on the server |
| 06 | Debug endpoints and an unrestricted SSRF with method and header control | Remove debug endpoints from public hosts and restrict webhook targets, methods and headers |
