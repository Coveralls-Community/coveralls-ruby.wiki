### Using Coveralls with CircleCI 2.0

**Warning**: This will require the proposed changes https://github.com/Coveralls-Community/coveralls-ruby/pull/24/files

Setup your required environment variables

```
COVERALLS_PARALLEL=true
COVERALLS_REPO_TOKEN=
COVERALLS_SERVICE_NAME=CIRCLECI
```

Getting coveralls to work with workflows and parallel builds. 

```yml
version: 2.1

# This is entirely unique to your app, but leaving an example for completeness
executors:
  my-simple-executor:
    docker:
      - image: circleci/ruby:2.6.1-node
  my-executor:
    environment:
      FOO: bar
      RAILS_ENV: test
    docker:
      # specify the version you desire here
      - image: circleci/ruby:2.6.1-node
      - image: circleci/postgres:10.6-alpine
      - image: redis:5.0.0
    working_directory: ~/my-app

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
    executor: my-simple-executor
    steps:
      - run:
          name: Notify coveralls
          command: |
            curl -k https://coveralls.io/webhook?repo_token=${COVERALLS_REPO_TOKEN} -d "payload[build_num]=${CIRCLE_WORKFLOW_ID}&payload[status]=done"

workflows:
  version: 2
  test:
    jobs:
      - test
      - notify_coveralls
```

References:

- [Official documentation on parallel builds](https://docs.coveralls.io/parallel-build-webhook)
- [CircleCI 2.0 and webhooks](https://discuss.circleci.com/t/circleci-2-0-notifications-webhooks/19075/8)
- [CircleCI 2.0 and webooks pt 2](https://discuss.circleci.com/t/webhook-support-removed-from-documentation-still-supported/19984)
- [... pt 3](https://discuss.circleci.com/t/webhooks-not-working-with-circleci-v2/20623)
- ["Mocking" legacy webhooks via workflows](https://github.com/circleci/circleci-docs/issues/2411)