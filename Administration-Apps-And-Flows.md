# Administration Apps and Flows

These apps and flows exist within the `Admin Factory` solution within the`MPA - Pipeline Orchestrator` environment within the `Rooms Of The House` Tenant.

[Link to Admin Factory Solution](https://make.preview.powerapps.com/environments/a36d2b30-c1ec-e56b-af81-b9303de57d0f/solutions/5509eb8a-db15-ee11-8f6e-00224808d407/objects/all?utm_source=github-microsoft-templates-for-power-platform-repo)

## Solution Deployer App

This application is a canvas app that is used to deploy solutions across enviornments. 

**Expected Scenarios:**

Deploy `mpa_SAPBase` from `MPA - Base Dev` -> `MPA - App Dev`

Deploy `mpa_SAPBase` from `MPA - Base Dev` -> `MPA - Test`

Deploy `mpa_SAPProcurement` from `MPA - App Dev` -> `MPA - Test`

The source enviornment must contain the unmanaged version of the solution.

The target environment is the environment where you'd like your managed version of the solution to be deployed into.

## ReEnable All Suspended Flows Across All Environments Flow

This flow can be `DryRun` to view all flows across all enviornments that have been suspended by the Power Platform system. This is usually caused by a flow that errors out when ran for more than 90 days.

You can run this flow with `DryRun` set to `No` in order to automatically attempt to turn the suspended flows back on.
