# Installation
Start by installing the python dependencies for the test framework. These dependencies include the Selenium Python bindings which are utilized in functional tests.
```
pip install --upgrade -r dev-requirements.txt
```

Next install and run the RC Test LDAP Docker image. This image is hosted on the RC DockerHub registry, and is a structural mirror of production LDAP. All integration and functional test classes will check the environment for this image before executing tests, to avoid unintended consequences.
```
docker run -d -p 10389:389 --name="ldap-server" researchcomputing/rc-test-ldap
```

Finally install PhantomJS via NPM. Functional tests use the Selenium PhantomJS driver to programmatically interact with rendered web content. The functional test classes will manage the PhantomJS browser lifecycle.
```
npm install -g phantomjs
```

The `dev_settings.py` file provides a set of reasonable defaults for testing and your dev environment. 

# Running Tests
Make sure the [researchcomputing/rc-test-ldap](https://hub.docker.com/r/researchcomputing/rc-test-ldap/) Docker image is running, and then run the test suite:
```
python manage.py test
```

# Writing Tests
All RCAMP test cases should be subclasses of one of the _Safe Test Classes_ listed below. These safe classes perform host checks prior to execution to ensure tests are not being run against prod resources. Each class has inline documentation, and will only be introduced here.
* `SafeTestCase` [source](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/lib/test/utils.py#L46) - This test case is intended for unit-style tests that have no dependencies outside of the Django test framework.
* `LdapTestCase` [source](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/lib/test/ldap.py#L56) - This test case is intended for integration-style tests that are dependent upon a live LDAP server backend.
* `SafeStaticLiveServerTestCase` [source](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/lib/test/functional.py#L22) - Intended for functional tests for unauthenticated pages. This test case assumes a live LDAP server backend.
* `UserAuthenticatedLiveServerTestCase` [source](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/lib/test/functional.py#L63) - Intended for functional tests for authenticated pages. This test case creates two pairs of auth and LDAP users, one suffixed and the other not, and a set of helper methods for logging in and out of RCAMP.

**Good Examples** demonstrating use of the above safe test cases can be found in [accounts.test_models](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/accounts/test_models.py) _(unit and integration tests)_ and [projects.test_functional](https://github.com/ResearchComputing/RCAMP/blob/issues/171/rcamp/projects/test_functional.py) _(functional tests)_.