## Setup Watson ML Community Edition in a New Virtual Private Cloud!

This guide will walk you through how to add this git repo to IBM Cloud Schematics. Once added, the schematic can be deployed to install a dedicated instance of PowerAI Vision inside of a Virtual Private Cloud.

## Creating Resources
## 1.
Log into https://cloud.ibm.com

## 2.
You need an IBM Cloud API Key to authenticate with the [IBM Cloud Terraform provider](https://ibm-cloud.github.io/tf-ibm-docs/)- see [provider.tf](https://github.com/FarrandTom/vpc-cloud-wmlce/blob/master/new_vpc_cluster/provider.tf). 

Go to the IAM API Keys control panel at https://cloud.ibm.com/iam/apikeys and choose "Create an IBM Cloud API Key." Name it whatever you like. 

Take note of the API Key- either by downloading it, or copying it to a text file, or both! **You will not be able to retrieve it again**. You can click the "eye" icon to expose the secret key temporarily- it should be a series of letters and numbers e.g. `y6_04YQqUIkqkc_Y1JJCX106URlaGrx5Cxxpl816vuim`. 

![IBM Cloud API key](https://github.com/FarrandTom/vpc-cloud-wmlce/blob/master/readme-images/api_key.png)

## 3. 
Navigate to the IBM Cloud Schematics page. This can be found at this [link](https://cloud.ibm.com/schematics), or by clicking on the hamburger menu in the top left of the cloud page and scrolling down to **Schematics**. 

![Schematics](https://github.com/FarrandTom/vpc-cloud-wmlce/blob/master/readme-images/schematics.png)

From here you will want to create a new workspace, and fill in the following form- the screenshot below shows how you could choose to populate it.

![Workspace form](https://github.com/FarrandTom/vpc-cloud-wmlce/blob/master/readme-images/workspace_form.png)

|Field  |Description   |Example   |
|---|---|---|
|Workspace name   |The name for the new workspace you are creating. Select whatever you like. (Required)|create_-vpc_cluster|
|Tags   |Tags can be used to help organise your resources. (Optional)  |test, tutorial   |
|Resource group   |The resource group to deploy the infrastructure into when the schematic is triggered. (Required)   |systems-ai   |
|Description (optional)  |Descriptive blurb to inform yourself/others what this schematic does. (Optional) | A VPC cluster with WMLCE installed on a single VSI.  |
|Github or Gitlab repository URL  |The repository containing the Terraform code which is used to provision the infrastructure. This should link back to this repository- as shown in the example. (Required)   |  https://github.com/FarrandTom/vpc-cloud-wmlce/tree/master/new_vpc_cluster |

Once this form is filled in, select the **Retrieve Input Variables** button. 

![Retrieve input variables](https://github.com/FarrandTom/vpc-cloud-wmlce/blob/master/readme-images/retrieve_input_variables.png)

## 4. 
Next, we shall populate the input variables required to provision our cluster. Upon retrieving the input variables a table will appear which provides the name of the input variables, a brief description, and in some cases a default value. 

The table below lists the input variables which are to be changed from their default values, the others can be left as they are. The table also displays whether the variable should be flagged as sensitive (using the checkbox on the far right of the Input variables table on the Workspace page). Ensure not to copy any leading or trailing spaces!

|Input Variable   |Value   |Sensitive?   |
|---|---|---|
|`ibmcloud_api_key`   | <Your IBM Cloud API key (see step 2)>   | Yes  |
|`vpc_basename`   | `wmlce-vpc` (Tailor to something more memorable)  |   |

Other important input variables are displayed below. These can be left with their default values, but to tailor the infrastructure which is provisioned to your needs they should be customised. 

|Input Variable   |Description   |
|---|---|
|`vm_name`   |Name of the VSI upon which PowerAI Vision will be installed.|
|`vm_profile`   |The compute power assigned to the VSI hosting PowerAI Vision. GPU compute profiles can be viewed here: https://cloud.ibm.com/docs/vpc?topic=vpc-profiles#gpu   |
|`python_package_list`   | By default this will install WMLCE and Jupyterlab. There is nothing stopping you adding more packages later.|
|`volume_name`   | Name of the block storage volume which will be used to persist user generated data.  |
|`volume_capacity`   | The size in GB of the block storage volume in which data and logs will be persisted. NOTE: The IOPS can also be changed if more throughput is required.  |

**Avoid using underscores when naming your VM, or your block volume.**

If you are creating multiple VPCs it is worth noting that they will each be given unique SSH key names (`ssh_key`).

Next create your new plan, by selecting **Create** on the right hand pane. Finally, you will want to apply your plan. Click **Apply Plan** to kick this process off.

![Apply plan button](https://github.com/FarrandTom/vpc-cloud-wmlce/blob/master/readme-images/apply_plan.png)

Alternately you can do a "dry run" of the plan by choosing **Generate Plan**. This will show you which infrastructure is going to be provisioned by your plan.

***

The input variables required for spinning up new WMLCE instances in existing VPCs are slightly different, but are documented here:
* New WMLCE instance, with existing block storage: [Link](https://github.com/FarrandTom/vpc-cloud-wmlce/tree/master/existing_storage).
* New WMLCE instance, with new block storage: [Link](https://github.com/FarrandTom/vpc-cloud-wmlce/tree/master/new_storage).

***

## 5. 
Now that your plan is being applied you can view the logs live. If you are installing the full WMLCE bundle the process will take approximately 40 minutes.

Once the plan has been applied the logs will display three key pieces of information: 
* The internet facing URL of your Jupyterlab workbenche.g. `https://169.48.155.123:443/lab`
* The access token e.g. `vMCH82fVYNzTLLTW`
* The private RSA key for the VSI. This will allow you to SSH into the box either to debug or administer the system. If you need to ssh into the instance you may paste the key into a file called "private.key" set its permissions to "600" and then SSH from your laptop to the IP address. e.g.

```
$ vim private.key
$ chmod 600 private.key
$  ssh -i private.key root@169.48.154.123
Welcome to Ubuntu 18.04.3 LTS (GNU/Linux 4.15.0-66-generic ppc64le)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Wed Jan  8 21:33:22 CST 2020

  System load:  0.16              Processes:              590
  Usage of /:   6.3% of 97.92GB   Users logged in:        0
  Memory usage: 3%                IP address for enp0s1:  10.240.0.4
  Swap usage:   0%                IP address for docker0: 172.17.0.1

 * Overheard at KubeCon: "microk8s.status just blew my mind".

     https://microk8s.io/docs/commands#microk8s.status

66 packages can be updated.
28 updates are security updates.

Your Hardware Enablement Stack (HWE) is supported until April 2023.

Last login: Wed Jan  8 11:28:29 2020 from 136.49.83.203
root@vision-prod-vm1:~# 
```

***

## Destroying Resources
To destroy all of the resources associated with this plan, you can select **Actions** -> **Delete** and then remove all associated resources with the workspace and/or delete the workspace itself. 

![Delete action](https://github.com/FarrandTom/vpc-cloud-wmlce/blob/master/readme-images/delete_action.png)

To simply stop, and destroy the VSI running WMLCE (and release the Floating IP address associated) but keeping all other infrastructure related to the VPC running visit the VPC Compute page: https://cloud.ibm.com/vpc-ext/compute/vs

***

All of these actions are also accessible through REST APIs, or the ibmcloud CLI. This can help to automate the provisioning of infrastructure inside of production workflows.

***

## Debugging and Troubleshooting

Debugging should be done readily through the logging interface. If the provisioning fails, most of the time it is a temporary error, and so the best thing to do is to simply delete the associated resources, and re-apply the plan. 

If that does not work be sure to go back through and check you have correctly filled in the variables. Ensure that none of your variable names include an underscore, as I have had issues with this in the past.

Finally, if you are still stuck please open an [issue](https://github.com/FarrandTom/vpc-cloud-wmlce/issues) and I will get back to you ASAP!
