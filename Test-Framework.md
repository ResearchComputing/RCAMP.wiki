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