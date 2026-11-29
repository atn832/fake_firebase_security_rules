## 0.6.1

Widened dependency to equatable from `^2.0.5` to `>=2.0.5 < 4.0.0` ([PR-12](https://github.com/atn832/fake_firebase_security_rules/pull/12)). Thank you [AngeloAvv](https://github.com/AngeloAvv)!

## 0.6.0

* **BREAKING CHANGE**: Updated `cel` dependency to 0.6.0 for stricter evaluation of missing key values. For example, when evaluating `request.auth == null`, `request.auth` has to be defined as `null`. If `auth` is missing, it will throw an exception.

## 0.5.4

* Updated the SDK dependency to 3.0 (to be able to use Records).
* Removed the dependency on package:tuple.

Thank you [devoncarew](https://github.com/devoncarew)! [PR-10](https://github.com/atn832/fake_firebase_security_rules/pull/10)

## 0.5.3

Upgraded logger to ^2.0.2. Thank you [cedvdb](https://github.com/atn832/fake_firebase_security_rules/pull/5)!

## 0.5.2

* When evaluating allow statements
  * Interpet runtime exceptions as evaluating to `false`, ie not allowed.
  * Pretty-print runtime exceptions.
* Pretty-print warnings for unsupported features.

## 0.5.1

Force paths to not start with a '/'.

## 0.5.0

Initial version.
