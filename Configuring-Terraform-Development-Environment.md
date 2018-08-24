So I've been doing a lot of work with a set of open source tools lately, specifically <a href="https://www.terraform.io/" target="_blank" rel="noopener">TerraForm</a> and <a href="https://www.packer.io/" target="_blank" rel="noopener">Packer</a>.  TerraForm at its core is a method of implementing truly Infrastructure as Code, and does so by providing a simple function style language where you can create basic implementations for the cloud, and then leverage resource providers to deploy.  These resource providers allow you to deploy to variety of cloud platforms (the full list can be found <a href="https://www.terraform.io/docs/providers/" target="_blank" rel="noopener">here</a>).  It also provides robust support for debugging, targeting, and supports a desired state configuration approach that makes it much easier to maintain your environments in the cloud.

Now that being said, like most open source tools, it can require some configuration for your local development environment and I wanted to put this post together to describe it.  Below are the steps to configuring your environment.
<h3>Step 1:  Install Windows SubSystem on your Windows 10 Machine</h3>
To start with, you will need to be able to leverage bash as part of the Linux Subsystem.  You can enable this on a Windows 10 machine, by following the steps outlined in this guide:

<a href="https://docs.microsoft.com/en-us/windows/wsl/install-win10">https://docs.microsoft.com/en-us/windows/wsl/install-win10</a>

Once you’ve completed this step, you will be able to move forward with VS Code and the other components required.
<h3>Step 2:  Install VS Code and Terraform Plugins</h3>
For this guide we recommend VS Code as your editor, VS code works on a variety of operating systems, and is a very light-weight code editor.

You can download VS Code from this link:

<a href="https://code.visualstudio.com/download">https://code.visualstudio.com/download</a>

Once you’ve downloaded and installed VS code, we need to install the VS Code Extension for Terraform, to do so, open VS Code and you will see something similar to the following:

<img class="alignnone size-medium wp-image-166" src="/wp-content/uploads/2018/08/1-1-300x176.png" alt="" width="300" height="176" />

Click on the extension icon, show below in the middle:

<img class="alignnone size-medium wp-image-167" src="/wp-content/uploads/2018/08/2-168x300.png" alt="" width="168" height="300" />

Once you’ve clicked that icon, do a search for “Terraform”:

<img class="alignnone size-medium wp-image-168" src="/wp-content/uploads/2018/08/3-300x123.png" alt="" width="300" height="123" />

Then click “Install” and “Reload” when completed.  This will allow you to have intelli-sense and support for the different terraform file types.
<h3>Step 3:  Opening Terminal</h3>
You can then perform the remaining steps from the VS Code application.  Go to the “View” menu and select “integrated terminal”.  You will see the terminal appear at the bottom:

By default, the terminal is set to “powershell”, type in “Bash” to switch to Bash Scripting.   You can default your shell following this guidance - <a href="https://code.visualstudio.com/docs/editor/integrated-terminal#_configuration">https://code.visualstudio.com/docs/editor/integrated-terminal#_configuration</a>
<h3>Step 4:            Install Unzip on Subsystem</h3>
Run the following command to install “unzip” on your linux subsystem, this will be required to unzip both terraform and packer.
<p style="text-align: center;"><em>sudo apt-get install unzip</em></p>

<h3>Step 5:            Install TerraForm</h3>
You will need to execute the following commands to download and install Terraform, we need to start by getting the latest version of terraform.

Go to this link:

<a href="https://www.terraform.io/downloads.html">https://www.terraform.io/downloads.html</a>

And copy the link for the appropriate version of the binaries for TerraForm.

Go back to VS Code, and enter the following command:
<p style="text-align: center;"><em>wget {url for terraform}</em></p>
Then Run the following commands in sequence:
<p style="text-align: center;"><em>unzip {terraform.zip file name}</em></p>
<p style="text-align: center;"><em>sudo mv terraform /usr/local/bin/terraform</em></p>
<p style="text-align: center;"><em>rm {terraform.zip file name}</em></p>
Confirm the installation by typing the following command:
<p style="text-align: center;"><em>terraform --version</em></p>

<h3>Step 6:            Install Packer</h3>
To start with, we need to get the most recent version of packer.  Go to the following Url, and copy the url of the appropriate version.

<a href="https://www.packer.io/downloads.html">https://www.packer.io/downloads.html</a>

Go back to VS Code and execute the following commands:
<p style="text-align: center;"><em>wget {packer url}</em></p>
<p style="text-align: center;"><em>unzip {packer.zip file name}</em></p>
<p style="text-align: center;"><em>sudo mv packer /usr/local/bin/packer</em></p>
<p style="text-align: center;"><em>rm {packer.zip file name}</em></p>

<h3>Step 7:            Install Azure CLI 2.0</h3>
Go back to VS Code again, and download / install azure CLI.  To do so, execute the steps and commands found here:

<a href="https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-apt?view=azure-cli-latest">https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-apt?view=azure-cli-latest</a>
<h3>Step 8:            Authenticating against Azure</h3>
Once this is done you are in a place where you can run terraform projects, but before you do, you need to authenticate against Azure.  This can be done by running the following commands in the bash terminal (see link below):

<a href="https://docs.microsoft.com/en-us/azure/azure-government/documentation-government-get-started-connect-with-cli">https://docs.microsoft.com/en-us/azure/azure-government/documentation-government-get-started-connect-with-cli</a>

Once that is completed, you will be authenticated against Azure and will be able to update the documentation for the various environments.

<strong>NOTE:  Your authentication token will expire, should you get a message about an expired token, enter the command, to refresh:</strong>
<p style="text-align: center;"><em>az account get-access-token</em></p>
Token lifetimes can be described here - <a href="https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-token-and-claims#access-tokens">https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-token-and-claims#access-tokens</a>
<h3>Step 8:            Run Terraform Plan</h3>
The first time you try and execute the terraform plan, we must complete the following steps.  Firstly, we need to make sure the tf-deploy.sh file is configured correctly for line returns for Linux.  Open this file in VS Code and in the lower left hand corner, you will see a “CRLF”, click on this and select “LF”, and then click “Ctrl-S” to save the file.

Then from your integrated terminal enter the following command:
<p style="text-align: center;"><em>./tf-deploy.sh -c azure -e sus1 -a plan</em></p>
Now note the “sus1” is the environment name, which can be found in the folder structure of the template, this allows you to separate configuration from your infrastructure code.

Once you execute the plan, you will be provided a list  of everything that will be added, or destroyed by TerraForm, be careful to review this list for more detail before executing to make sure you aren’t affecting a change negatively.
<h3>Step 9:            Run TerraForm Apply</h3>
When you are ready to execute the plan, enter the following command:
<p style="text-align: center;"><em>./tf-deploy.sh -c azure -e sus1 -a apply</em></p>
Now this will apply the changes to the subscription, you will be prompted with an “Are you sure?” message, be sure to enter “yes” (case sensitive) to continue.

<strong>NOTE:  Now if you haven’t run packer before to create the image, you will have to do so using the steps in the README.md file in the “packer” folder, prior to running the “apply”.</strong>
<h3><strong> </strong>Step 10:          Targeting modules</h3>
As you continue to work with a terraform template, you will want to “target” specific modules.  Terraform leverages a graph to map dependencies, but this allows you the option of focusing to pushing updates only for specific modules that you leverage.

First you would run a plan:
<p style="text-align: center;"><em>./tf-deploy.sh -c azure -e sus1 -a plan</em></p>
You will then be provided with output like what is shown below, the results of the plan indicate the following:

&lt;&lt;Insert results&gt;&gt;

Now, if I scroll up, I can review everything Terraform is going to create, and would see it displayed similar to the following:

&lt;&lt;Insert Details for Results&gt;&gt;

The power of targeting is that I can review the plan, and identify a subset of resources that I actually want to “target” or execute on.  I can do this by copying the references  which  are displayed in green.  Say I want to create only a specific vm, it would be similar to what is shown below:

&lt;&lt;Insert Targeting namespace&gt;&gt;

This is done leveraging the “-t” parameter and specifying the changes you want to make.  Similar to what is shown below:
<p style="text-align: center;"><em>./tf-deploy.ash -c azure -e sus1 -a plan -t module.lzoo.azurerm_virtual_machine.vm[0]</em></p>
If I re-run the plan, with that command, I get the following:

&lt;&lt; Insert Targetted Plan&gt;&gt;

Now an important note is the results of the plan, which is the following, notice it is less than the original plan:

&lt;&lt;Insert Targeted summary&gt;&gt;

Terraform implements a graph, which maps dependencies, so if I ask it to create a single vm, it will create all lower level resources that VM dependences on, and those will automatically be included.

This type of annotation will allow you to target a subset of resources rather than pushing updates to the entire environment and becomes crucial when you are working with live production environments.
<h3><strong> </strong>Step 11:          Generating an image with Packer</h3>
So, the next step before you run TerraForm is to ensure that you have a valid image created by Packer to be leveraged for the Virtual Machines you are going to create.  The benefits of Packer are that it really provides the ability to create a custom image for all the VMs you deploy as part of your implementation.  This is done from the VS Code terminal, with the following command:
<div>
<div style="text-align: center;"><em>packer build -var-file sus1.json ubuntu.json</em></div>
<div></div>
<div>Prior to running the command, make sure you are in the appropriate folder of the json files that provide the packer configuration.  I will be talking more about the template I use in the next post.</div>
</div>