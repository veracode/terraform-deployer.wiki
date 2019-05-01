# Introduction

The Seek-and-Deploy Terraform Deployer is built into a Docker Container for use in Gitlab pipelines.  This makes the deployment phase of a pipeline fairly simple, since the container has both the Deployer and Terraform already installed.

When we first started out, we'd install the Deployer and Terraform as part of a pipeline `begin_script`. But this became tedious as every pipeline needed to install the same huge list of tools to support Terraform and the Deployer.  Therefore, to abstract the entire process, we now just build it as a Docker Container and publish that at both Gitlab and Docker Hub.

# Pipeline Example

```
variables:
    GIT_SUBMODULE_STRATEGY: recursive
    AWS_ACCESS_KEY_ID: ${DEV_AWS_ACCESS_KEY_ID}
    AWS_SECRET_ACCESS_KEY: ${DEV_AWS_SECRET_ACCESS_KEY}
    CREDS: "gitlab-ci-token:${CI_JOB_TOKEN}"
    DEPLOYER_IMAGE: "pllsaph/seek-and-deploy:python3.7"


stages:
  - deploy
  - test
  - tear_down
  - cleanup_failed_deploy
  - tag

deploy-core:
  stage: set_up
  image: "${DEPLOYER_IMAGE}"
  when: always
  except:
    - tags
  script:
    - configure-aws.sh
    - git clone https://${CREDS}@gitlab.com/seek-and-deploy/core-infrastructure.git /builds/core-tf
	- CORE_TEMPLATE="/builds/core-tf/config/oncam_core_template.json"
	- SHARED_ENV_CONFIG="launch_configs/core-tf_${CI_PIPELINE_ID}.json"
	- gen_config -c ${CORE_TEMPLATE} -o ${SHARED_ENV_CONFIG}
	- deployer -v ${SHARED_ENV_CONFIG} --bootstrap --skip-download --debug
  artifacts:
    paths:
      - launch_configs/*
    when: always
    expire_in: 2 hours
  except:
    - tags

undeploy-core:
  stage: tear_down
  image: "${DEPLOYER_IMAGE}"
  dependencies:
    - deploy-saltmaster
    - test-saltmaster
  when: always
  except:
    - tags
  script:
    - *version_resolver
    - configure-aws.sh
    - git clone https://${CREDS}@gitlab.com/onvucloud/infrastructure/core-tf.git /builds/core-tf
    - /usr/local/bin/deployer destroy -v ${SM_ENV_CONFIG}
    - /usr/local/bin/deployer destroy -v ${SHARED_ENV_CONFIG}
  except:
    - tags

```

## Explanation of the Example

Let's tear this apart a bit. Obviously this is not an example of a complete `.gitlab-ci.yml`, but it is a valid pipeline configuration.

### Variables

```
variables:
    GIT_SUBMODULE_STRATEGY: recursive
    AWS_ACCESS_KEY_ID: ${DEV_AWS_ACCESS_KEY_ID}
    AWS_SECRET_ACCESS_KEY: ${DEV_AWS_SECRET_ACCESS_KEY}
    CREDS: "gitlab-ci-token:${CI_JOB_TOKEN}"
    DEPLOYER_IMAGE: "pllsaph/seek-and-deploy:python3.7"
```

The `variables:` section lists some basic variables we'll use in our different stages.  As you can see, I've defined my AWS credentials using Gitlab Environment Variables, which default to my development environment. In a production deployment stage, I would over-ride those locally with the production values.

The `CREDS:` variable (admittedly poorly named) specifies the Gitlab credentials which allow us to clone other repositories than the one this container is running a pipeline for. See the Gitlab [Predefined environment variables reference](https://docs.gitlab.com/ee/ci/variables/predefined_variables.html) and [GitLab CI/CD environment variables](https://docs.gitlab.com/ee/ci/variables/) documentation for more information.

The `DEPLOYER_IMAGE:` variable defines the name of the Docker container image we want to use in the stages. This is currently set to use the container with the `python3.7` tag (there is a corresponding `python2.7` tag for the legacy version of the the Deployer prior to the update which is no longer maintained.)

Should you want to experiment with different versions or builds of the Deployer container, you simply need to change the tag to another valid container image.


### Stages
```
stages:
  - deploy
  - test
  - tear_down
  - cleanup_failed_deploy
  - tag
```

This is pretty straight-forward. We're merely listing the stages we want to exist in this pipeline.  The `deploy` and `tear_down` stages are the ones we're really interested in, and which we'll discuss further down.

The `test` stage is where we would test that our deployment succeeded. For example, if we were deploying a serverless application, we might have a script that validates the API Gateway+Lambda. If we deployed an ec2 instance with a webserver on it, we might check to see to see if we can connect on ports 80/443 and validate TLS certs, or something.

The `cleanup_failed_deploy` is identical to the tear_down, except that it runs `when: on_failure` if one of its `dependencies:` fails. This is a last-ditch effort to tear everything down should there be a failure. However, if the normal `tear_down` stage fails, chances are the `cleanup_failed_deploy` will too. But not always!


The `tag` stage will run only on master and tag the "build" with the proper release tag, whatever that happens to be for you.

### deploy_core

```
deploy-core:
  stage: set_up
  image: "${DEPLOYER_IMAGE}"
  when: always
  except:
    - tags
  script:
    - configure-aws.sh
    - git clone https://${CREDS}@gitlab.com/seek-and-deploy/core-infrastructure.git /builds/core-tf
	- CORE_TEMPLATE="/builds/core-tf/config/oncam_core_template.json"
	- SHARED_ENV_CONFIG="launch_configs/core-tf_${CI_PIPELINE_ID}.json"
	- gen_config -c ${CORE_TEMPLATE} -o ${SHARED_ENV_CONFIG}
	- deployer -v ${SHARED_ENV_CONFIG} --bootstrap --skip-download --debug
  artifacts:
    paths:
      - launch_configs/*
    when: always
    expire_in: 2 hours
  except:
    - tags
```

There is a lot going on here, and I'm not going to explain every line, only the relevant ones.

#### image

The `image` line is where we select the Docker container required to run this stage of our pipeline. In this case, `image: "${DEPLOYER_IMAGE}"` sets the image to the value of `DEPLOYER_IMAGE: "pllsaph/seek-and-deploy:python3.7"` as defined in the `variables:` section at the top.

#### script

The `script` section is where all the action is. Each line is executed in the context of our `${DEPLOYER_IMAGE}` container. 

First we run `configure-aws.sh`, which is shipped with the container and is part of the Deployer project. This script simply sets up the `~/.aws/` directory with the `~/.aws/config` and `~/.aws/credentials` file which the Deployer and Terraform will need in order to access the AWS API.

There is an assumption that the profile listed in your Deployer config files (discussed in the [Basic Usage](Basic-Usage.md) documentation, is the same as the AWS Account alias string in Amazon AWS. For example, your Account ID is a long string of numbers like `12345678910`. The alias for this might be `aws-myco-dev`.  The deployer will obtain this string, based on the account ID it has access to with the AWS API Credentials being used as defined in the `variables` section.
