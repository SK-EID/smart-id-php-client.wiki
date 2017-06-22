# Intentional exceptions

There are few exceptions, that are thrown, so that one who integrates this client can informatively notify user of what happened. They correspond to "[Session end result codes](https://github.com/SK-EID/smart-id-documentation#5-session-end-result-codes)" that Smart-ID service provides.

All of those exceptions extend one exception class called `SmartIdException`. Few of the exceptions to keep an eye for are:
* `UserRefusedException`
* `SessionTimeoutException`
* `DocumentUnusableException`