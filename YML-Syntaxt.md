# image
To specify specific image to use for the pipeline.

```
image: node:23-alpine
```

# only
To specify that the job to be executed in specific branch you can specify branch name using "only".
Build image job below can only be executed in main branch.

```
build_image:
  only: 
    - main
  stage: build
  script:
    - echo "Build Image $image_repository:$image_tag"
    - echo "build completed"
```

# Workflow
To control more complex logic in YML you can use workflow.
In this example the pipeline will only execute when code changes in main branch and during merge/pull request. 
```
workflow:
  rules:
    - if: $CI_COMMIT_BRANCH != "main" && $CI_PIPELINE_SOURCE != "merge_request_event"
      when: never
    - when: always
```
# Variable

In yml file you can also specify local variable using for the entire pipeline or for specific job, depend on where you declare the variable.
below is the variable for the entire pipelin.

```
variables:
  image_repository: docker-image
  image_tag: 1.04
```
