### Using Coveralls with CircleCI 2.0

Setup your required environment variables

```
COVERALLS_PARALLEL=true
COVERALLS_REPO_TOKEN=
COVERALLS_SERVICE_NAME=CIRCLECI
```

Getting coveralls to work with workflows and parallel builds. 

```yml
jobs:
  test:
    parallelism: 2
    executor: my-executor
    steps:
      # [... truncated]
      - run:
          name: Run tests
          command: |
            TEST_FILES="$(circleci tests glob 'spec/**/*_spec.rb' | circleci tests split --split-by=timings --total=2)"
            echo $TEST_FILES
            mkdir /tmp/test-results
            bundle exec rspec --format progress \
                            --format RspecJunitFormatter \
                            --out /tmp/test-results/rspec.xml \
                            --format progress \
                            -- ${TEST_FILES}

      # collect reports
      - store_test_results:
          path: /tmp/test-results
      - store_artifacts:
          path: /tmp/test-results
          destination: test-results
      - store_artifacts:
          path: /coverage
          destination: coverage
  notify_coveralls:
    executor: my-executor
    steps:
      - run:
          name: Notify coveralls
          command: |
            curl -k https://coveralls.io/webhook?repo_token=${COVERALLS_REPO_TOKEN} -d "payload[build_num]=${CIRCLE_BUILD_NUM}&payload[status]=done"

workflows:
  version: 2
  test:
    jobs:
      - test
      - notify_coveralls
```