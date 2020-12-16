# Overview

This page is used for documentation on Azure Pipelines (AZP)


Need help, speak to:
* mattclay
* jborean93
* gundalow


# Work needed
* [Progress of moving collections to AZP](https://github.com/ansible-collections/overview/issues/124)

# How to migrate from Shippable to AZP



(fixme steps here)


# Technical details

## Azure DevOps Account

- Either sign in with your GitHub account or sign in with your Microsoft account and link it.
  - Verification Steps
    - Visit https://dev.azure.com/ and confirm you are redirected to your dashboard
    - Verify your User Settings (top right icon next to your profile picture)

## Components
(fixme list repos)


* Nightly jobs are configured per repo via [.azure-pipelines/azure-pipelines.yml](https://github.com/ansible-collections/community.crypto/blob/52f7f0212be4dd3c853d403d6a21fd349cbc1240/.azure-pipelines/azure-pipelines.yml#L15-L22)