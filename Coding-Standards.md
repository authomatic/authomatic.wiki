**Note** many of these guidelines are not yet in force, but are being worked towards, so should be considered for all future coding.

# Validation

## PEP8

* Code should pass PEP8 validation...
  * and long lines should be avoided, but not at the expense of readability. (`pep8 --ignore=E501`).

## pylint

* Code should pass pylint validation.
* `# pylint: disable=xxx` is allowed where there is a clear reason for doing so. Please document as necessary.

# Idiomatic Python

* Is to be preferred wherever possible. See: http://python.net/~goodger/projects/pycon/2007/idiomatic/handout.html

# Python versions

* Currently authomatic supports both python 2.x and 3.x - please be aware of this when coding and testing code.

# Testing

* unit and functional tests should be created wherever possible.
* travis should be used to test both the validation steps above, and any unit tests.
* local testing may be necessary for functional testing of some providers, since this may involve captchas etc which cannot be automated.

# Versioning

* Semantic versioning should be used, see https://semver.org for details.
