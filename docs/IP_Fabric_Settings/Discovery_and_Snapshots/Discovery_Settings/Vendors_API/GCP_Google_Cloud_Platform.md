---
description: This section contains information on how to set up API discovery for GCP.
---

# Google Cloud Platform (GCP)

## How To Enable GCP APIs

Since version 7.8 and above requires these GCP APIs to be enabled for full functionality:

- Cloud Resource Manager API (cloudresourcemanager.googleapis.com)
- Compute Engine API (compute.googleapis.com)
- Network Connectivity API (networkconnectivity.googleapis.com)

More APIs are required for IP Fabric version 8.1 and above:

- Network Security API (networksecurity.googleapis.com)
- Cloud Asset API (cloudasset.googleapis.com)

IP Fabric version 8.2 and above also requires:

- Service Usage API (serviceusage.googleapis.com). Enable it in the project that hosts the service account.

1. Select the project where you want to enable the API:

   ![Select a project](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_selectAProject.webp)

2. Navigate to **APIs & Services --> API Library --> Browse**, search for the API, and select it:

   ![Go to API Explorer](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_goToApiExplorer.webp)

3. Enable the API:

   ![Enable the API](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_enableTheApi.webp)

4. Repeat these steps for all required APIs and projects.

## How To Create a Custom Role

1. Select your organization. If you don’t have an organization, or if you prefer not to grant IP Fabric access to the entire organization, you can create the custom roles at the project level:

   ![Select your organization](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_selectOrganization.webp)

2. Navigate to **IAM & Admin --> Roles**:

   ![Navigate the IAM](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_navigateToIAM.webp)

3. Create a custom role and assign the following required permissions:

   For IP Fabric version 7.8 and above:

   ```
   resourcemanager.projects.list (organization-level permission)
   resourcemanager.projects.get
   networkconnectivity.regionalEndpoints.get
   networkconnectivity.regionalEndpoints.list
   compute.addresses.list
   compute.autoscalers.list
   compute.backendServices.get
   compute.backendServices.list
   compute.regionBackendServices.get
   compute.regionBackendServices.list
   compute.firewalls.list
   compute.forwardingRules.list
   compute.instanceGroupManagers.list
   compute.instanceGroups.list
   compute.instanceTemplates.list
   compute.instances.list
   compute.interconnectAttachments.list
   compute.networkEndpointGroups.list
   compute.networkEndpointGroups.get
   compute.networks.list
   compute.routers.get
   compute.routers.list
   compute.routes.list
   compute.serviceAttachments.list
   compute.subnetworks.list
   compute.targetGrpcProxies.list
   compute.targetHttpProxies.list
   compute.targetHttpsProxies.list
   compute.targetTcpProxies.list
   compute.targetVpnGateways.list
   compute.urlMaps.list
   compute.vpnGateways.list
   compute.vpnTunnels.list
   compute.zones.list
   ```

   Additional roles for IP Fabric version 7.9 and above:
   ```
   cloudfunctions.functions.list
   run.services.list
   appengine.services.list
   appengine.versions.list
   vpcaccess.connectors.get
   ```

   Additional roles for IP Fabric version 7.10 and above:
   ```
   compute.targetPools.get
   compute.targetPools.list
   ```

   Additional roles for IP Fabric version 7.11 and above:
   ```
   compute.networks.listPeeringRoutes
   ```

   More roles for IP Fabric version 7.12 and above:

   ```
   resourcemanager.organizations.get (organization-level permission)
   resourcemanager.folders.get (organization-level permission)
   resourcemanager.folders.list (organization-level permission)
   resourcemanager.projects.list (organization-level permission)
   networkconnectivity.hubs.list
   networkconnectivity.hubRoutes.list
   certificatemanager.certmapentries.list
   certificatemanager.certmaps.list
   certificatemanager.certs.list
   compute.sslCertificates.list
   compute.targetSslProxies.list
   ```

   More roles are required for IP Fabric version 8.1 and above:

   ```
   compute.firewallPolicies.list
   networksecurity.addressGroups.list
   cloudasset.assets.searchAllResources
   compute.globalNetworkEndpointGroups.get
   compute.regionNetworkEndpointGroups.get
   ```

   IP Fabric version 8.2 and above requires these extra roles:

   ```
   compute.disks.list
   compute.images.get
   serviceusage.services.list
   ```

   !!! info "Disabled GCP APIs"

       Starting with IP Fabric 8.2, discovery uses the Service Usage API to check which APIs are enabled in each project and skips requests to disabled APIs (Compute Engine, Network Security, Certificate Manager, Network Connectivity, Cloud Functions, Cloud Run). This prevents `SERVICE_DISABLED` errors in IP Fabric discovery and unnecessary entries in your GCP audit logs.

       The Service Usage API must be enabled in the project that hosts the service account, and the role must include `serviceusage.services.list` (also included in the predefined role `roles/serviceusage.serviceUsageViewer`). If the Service Usage API is not available, IP Fabric falls back to the previous behavior and sends all requests.

   IP Fabric version 8.3 and above also requires this permission for Cloud Interconnect discovery:

   ```
   compute.interconnects.list
   ```

   ![Create a role](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_createArole.webp)

## How To Generate a Private Key for Your GCP Service Account

1. Select a project for which you want to create a service account:

   ![Select a project](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_selectAProject.webp)

2. Navigate to **IAM & Admin --> Service Accounts**:

   ![Navigate to Service Accounts](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_gcpSideBarServiceAccount.webp)

3. Click **+ CREATE SERVICE ACCOUNT**:

   ![Create a service account](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_createAServiceAccount.webp)

4. Give it a name and click **CREATE AND CONTINUE**:

   ![Service account details](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_giveAServiceAccountName.webp)

5. Select the custom role you created in the previous step for the account, then click **CONTINUE**:

   ![Grant this service account access to project](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_selectAViewRole.webp)

6. In the last step, simply click **DONE**:

   ![Grant users access to this service account](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_finishAccountCreation.webp)

7. Search for the account that was just created and select it:

   ![Select the account](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_selectTheCreateAccount.webp)

8. Navigate to the **KEYS** tab, click **ADD KEY**, and select `Create new key`.
   (You can use your own key, but the properties must be the same as when you
   generate it. Therefore, it is highly recommended to use the `Create new key` option.)

   ![Create a new private key](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_selectToCreateANewKey.webp)

9. The key type we support is `JSON`. Click **CREATE**, and the private key will
   be downloaded to your computer.

   ![Generate a JSON key](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_selectJsonKey.webp)

## Grant the Service Account Access to Your Organization

1. Select your organization. (Alternatively, you can perform this step within individual projects.):

   ![Select your organization](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_selectOrganization.webp)

2. Navigate to **IAM & Admin --> IAM**, and click **Grant access**:

   ![Navigate to organization permissions](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_navigateToOrgPermissions.webp)

3. Enter the Service Account email address and assign the custom role:

   ![Grant organizational access](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_grantOrgAccess.webp)

## How To Load the `JSON` Key to IP Fabric

1. In the IP Fabric GUI, navigate to **Settings --> Discovery & Snapshots -->
   Discovery Settings --> Vendors API**, and click **+ Add**:

   ![Vendors API - Add](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_addingNewVendor.webp)

2. Select `Google Cloud Platform` from the list.

3. Move your key to the Drag&Drop area or select it from your computer, and
   enter the other required information:

   ![Add Connection - Google Cloud Platform](../../../../images/settings/discovery-snapshots/settings-discovery-snapshots_gcp_loadingKeyFile.webp)

## What Counts Against IP Fabric License

See [Licensing -- GCP](../../../../overview/licensing.md#gcp).

