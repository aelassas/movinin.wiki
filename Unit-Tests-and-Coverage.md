Below are the instructions to run unit tests and build coverage report.

## Unit Tests

* Follow the steps regarding the backend server in [Run from Source](https://github.com/aelassas/movinin/wiki/Run-from-Source) documentation
* To run the unit tests, run the following commands:
```
cd ./backend
npm install
npm test
```

Unit tests are written in `./backend/__tests__/` folder.

## Coverage

Once you run unit tests, a coverage report is automatically built in:
```
./backend/coverage
```

You can also view the coverage report [coveralls](https://coveralls.io/github/aelassas/movinin?branch=main) or [codecov](https://app.codecov.io/gh/aelassas/movinin).
