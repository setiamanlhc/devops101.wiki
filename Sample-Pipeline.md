```
image: node:23-alpine3.19

workflow:
  rules:
    - if: $CI_COMMIT_BRANCH != "main" && $CI_PIPELINE_SOURCE != "merge_request_event"
      when: never
    - when: always

variables:
  image_repository: docker-image
  image_tag: 1.04

stages:
  - test
  - build
  - deploy


unit_test:
  
  stage: test
  tags:
    - shell
    - ec2
    - remote
  before_script:
    - echo "executing prepare_test.sh"
    - chmod +x prepare_test.sh
    - ./prepare_test.sh
  script:
    - echo "Test"
  after_script:
    - echo "after test"
    - rm -r test_data

lint_test:
  stage: test
  tags:
    - docker
    - remote
    - ec2  
  before_script:
    - echo "Before Test"
  script:
    - echo "Lint Test"
    - npm version
  after_script:
    - echo "after test"

build_image:
  tags:
    - windows
    - arm 
  only: 
    - main
  stage: build
  script:
    - echo "Build Image ${image_repository}:${image_tag}"
    - echo "build completed"

push_image:
  tags:
    - windows
    - arm   
  only:
    - main
  needs:
    - build_image
  stage: build
  script:
    - echo "Build Image process"

deploy_image:
  only:
    - main
  stage: deploy
  script:
    - echo "Build deploy process"
```