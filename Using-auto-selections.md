## Introduction

The `auto-selection` parameter allows for the plugin to immediately render steps into a pipeline, instead of only responding to a `block` step with user-initiated execution.

This can look like the following in `pipeline.yaml`:

```yaml
steps:
  - plugins:
      - cultureamp/step-templates#v1.1.1:
          step-template: deploy-steps.yml
          step-var-names: ["type", "region"]
          auto-selections:
            - "production-us;production;us-west-1"
            - "production-eu;production;eu-west-2"
          selector-template: deploy-selector.yml
```

Your step template could be something like:

```yaml
# output for each selected environment
steps:
  - label: "Deploy to ${STEP_ENVIRONMENT} (${REGION})"
    depends_on: "build"
    command: "bin/ci_deploy"
    env:
      ENV: ${STEP_ENVIRONMENT}
    concurrency: 1
    concurrency_group: ${BUILDKITE_PIPELINE_SLUG}/${STEP_ENVIRONMENT}/${TYPE}/${REGION}/deploy
    agents:
      queue: ${AGENT}
```

## Problem

Now, when you push _to any branch_, `deploy-steps.yml` will be templated out for both `production-us` and `production-eu`. Depending on your environment and how the plugin is being used, this may be undesired.

There are (loosely) two options here:

1. Filter out the steps to run from `deploy-steps` using branch filters
2. Have a separate pipeline step for `main` vs non-`main` branches

## Option 1: Using branch filters

This use branch filters to filter the deploy steps that are templated out, rather than the step-templates plugin step itself.

Let's assume `main` is your default branch. If your `deploy-steps.yaml` changes to:

```yaml
# output for each selected environment
steps:
  - label: "Deploy to ${STEP_ENVIRONMENT} (${REGION})"
    depends_on: "build"
    branches: "${AUTO_SELECTION_DEFAULT_BRANCH:-*}"
    command: "bin/ci_deploy"
    env:
      ENV: ${STEP_ENVIRONMENT}
    concurrency: 1
    concurrency_group: ${BUILDKITE_PIPELINE_SLUG}/${STEP_ENVIRONMENT}/${TYPE}/${REGION}/deploy
    agents:
      queue: ${AGENT}
```

Then when step templates generates the steps for the auto-selected environments, `AUTO_SELECTION_DEFAULT_BRANCH` will be set to `main`, so the steps will only run on `main`: they will be filtered out on other branches.

## Option 2: Have multiple step-templates plugin steps

Alternatively, it's possible to use branch filtering so that only `main` branches run auto-selections. This occurs in the `pipeline.yaml` like so:

```yaml
steps:
  branches: "main"
  - plugins:
      - cultureamp/step-templates#v1.1.1:
          step-template: deploy-steps.yml
          step-var-names: ["type", "region"]
          auto-selections:
            - "production-us;production;us-west-1"
            - "production-eu;production;eu-west-2"
          selector-template: deploy-selector.yml

steps:
  branches: "!main"
  - plugins:
      - cultureamp/step-templates#v1.1.1:
          step-template: deploy-steps.yml
          step-var-names: ["type", "region"]
          selector-template: deploy-selector.yml
```

This is _possibly_ more clear what's going on, but requires duplication of the steps.
