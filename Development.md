todo
## Unit Tests
Sacredboard combines Python and JavaScript code. While the first runs on the backend, the latter is executed in
the user’s web browser.

### Python Tests
For Python, Sacredboard tests are written on top of the pytest framework.
To perform regression testing during the development, the fastest way is to
do so by executing:

`python setup.py test`

Test files are located in the `sacredboard/tests directory`

### JavaScript Tests
A compromise solution has been found in the QUnit framework that
can run both in the web browser and Node.js. Developers that do not want
/ cannot install Node.js may run the tests in their web browser by navigating
to http://localhost:5000/_tests when Sacredboard is running. The other
and preferred option is to download Sacredboard’s JavaScript dependencies
using the Node.js package manager (`npm`) and run the tests:

```bash
npm install
# Run JavaScript tests
npm test
# Run code style check
npm run lint
```

JavaScript tests are located in the `sacredboard/static/scripts/tests`
dictionary as modules. To let both the npm and web browser know which tests
to run, the corresponding test modules must be loaded both in the `tests/index.html`
and `tests/node_tests.js` files.