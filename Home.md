stages:
- build
- dockerbuild

variables:
  GIT_STRATEGY: clone
  EXPECTED_LABEL: "DevOps"
# podman_user: root
# podman_password: root@123
# payment_image_name: registry.dev.sbiepay.sbi:8443/library/epay_payment_gitlabcicd
# podman_regisry: registry.dev.sbiepay.sbi:8443
# image_version: v2


build:
  stage: build
  image: 
   name:  registry.dev.sbiepay.sbi:8443/ubi9/gradle-8.9-jdk-21:v3
   pull_policy: always
  script:
    - gradle build
    - ls -ltrh build/libs/ | grep -v "plain"
  artifacts:
    paths:
      - build/libs/
    when: on_success 
    expire_in: 1 week
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "develop"'
      when: always
    - when: never
  
dockerbuild:
  stage: dockerbuild
  dependencies:
    - build
  script:
    - ls -ltrh build/libs/
    - cp build/libs/epay_payment_service-*-SNAPSHOT.jar .
    - ls -ltrh
    - podman login -u root -p root@123 registry.dev.sbiepay.sbi:8443 --tls-verify=false
    - podman build -t registry.dev.sbiepay.sbi:8443/library/epay_payment_gitlabcicd:latest -f Dockerfile --tls-verify=false
    - podman push registry.dev.sbiepay.sbi:8443/library/epay_payment_gitlabcicd:latest --tls-verify=false
#   - podman login -u $podman_user -p $podman_password $docker_regisry  --tls-verify=false
#   - podman build -t $payment_image_name:$(date +%d%m%y)-v{version_number} or $CI_COMMIT_SHA -f Dockerfile --tls-verify=false
#   - podman push $payment_image_name:$(date +%d%m%y)-v{version_number} or $CI_COMMIT_SHA --tls-verify=false
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "develop" && $CI_MERGE_REQUEST_APPROVED == "true"'
      when: always
    - when: never

