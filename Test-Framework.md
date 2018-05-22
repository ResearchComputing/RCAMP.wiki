# Running Tests
Make sure the the `test-backends` Compose layer is up is running, and then run the test suite:
```
docker-compose \
  -f docker-compose.yml \
  -f docker-compose.test-backends.yml \
  -f docker-compose.dev.yml \
  run --rm --service-ports rcamp-uwsgi \
  bash -c 'python manage.py test'
```

# Writing Tests
All RCAMP test cases should be subclasses of one of the _Safe Test Classes_ listed below. These safe classes perform host checks prior to execution to ensure tests are not being run against prod resources. Each class has inline documentation, and will only be introduced here.
* `SafeTestCase` [source](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/lib/test/utils.py#L46) - This test case is intended for unit-style tests that have no dependencies outside of the Django test framework.
* `LdapTestCase` [source](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/lib/test/ldap.py#L56) - This test case is intended for integration-style tests that are dependent upon a live LDAP server backend.
* `SafeStaticLiveServerTestCase` [source](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/lib/test/functional.py#L22) - Intended for functional tests for unauthenticated pages. This test case assumes a live LDAP server backend.
* `UserAuthenticatedLiveServerTestCase` [source](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/lib/test/functional.py#L63) - Intended for functional tests for authenticated pages. This test case creates two pairs of auth and LDAP users, one suffixed and the other not, and a set of helper methods for logging in and out of RCAMP.

**Good Examples** demonstrating use of the above safe test cases can be found in [accounts.test_models](https://github.com/ResearchComputing/RCAMP/blob/dev/rcamp/accounts/test_models.py) _(unit and integration tests)_ and [projects.test_functional](https://github.com/ResearchComputing/RCAMP/blob/dev/rcamp/projects/test_functional.py) _(functional tests)_.