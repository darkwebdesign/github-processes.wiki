`.travis.yml`
```yaml
# .travis.yml
language: php

os: linux

dist: bionic

env:
    global:
        - CC_TEST_REPORTER_ID=<token>

php:
    - 7.1
    - 7.2
    - 7.3
    - 7.4
    - 8.0
    - 8.1
    - 8.2

before_install:
    - composer self-update --2

install:
    - composer install

before_script:
    - curl -L https://codeclimate.com/downloads/test-reporter/test-reporter-latest-linux-amd64 > ./cc-test-reporter
    - chmod +x ./cc-test-reporter
    - ./cc-test-reporter before-build

script:
    - XDEBUG_MODE=coverage vendor/bin/phpunit

after_success:
    - bash <(curl -s https://codecov.io/bash) -f build/logs/clover.xml
    - ./cc-test-reporter after-build --exit-code $TRAVIS_TEST_RESULT
```