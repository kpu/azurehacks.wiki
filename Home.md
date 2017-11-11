# Setup

Install the Azure command line tool: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli .  If you're in Edinburgh, this is already installed on gna.  

This guide assumes you received ``~/.azure`` from Kenneth or have run ``az login`` (if you have portal access).  

# Machine shopping

Prices: https://azure.microsoft.com/en-gb/pricing/details/virtual-machines/linux/

We typically use H16 instances for CPU and NV6 instances for GPU.  

## GPUs

Short version: use NV6 instances in ``westus2``, costing $1.093/hr/GPU.  And only use one GPU per VM.  

Azure has two GPU models: M60 (they call it NV6) and K80 (they call it NC6).  These are scattered through regions and have different [prices](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux).  The cheapest region for M60s is ``westus2``, costing $1.093/hr/GPU.  There are several cheapest regions for K80 GPUs including ``westus2``, costing $0.90/hr/GPU.  

Azure's multi-GPU performance is terrible for some reason.  Therefore we recommend lots of single-GPU instances.  If you'd like to verify Azure's terrible multi-GPU performance even with independent processes, here's how.  It's 6 cores per GPU.  So Standard_NV6 is one GPU, Standard_NV12 is two GPUs, and Standard_NV24 is four GPUs.  

## Regions

Azure has a bunch of different data centers.  The ones we use most often are ``westus2``, ``eastus'', and ``southcentralus''.  GPUs are cheapest in ``westus2''.  

# Resource groups

Create a resource group.  This bundles storage, VMs, network, etc into one thing.  The nice property here is that people will know what stuff is yours.  And you can delete the whole thing atomically.  You might want to have multiple of these to separate experiments.  Please put your name in the name of the group so Kenneth knows who to blame.  
```bash
az group create -l westus2 -n ${USER}-foo
```
Notice how I've selected region ``westus2''.  Anything else you create in that resource group will default to that region.  

If you want to delete everything under that (including stopping VMs), you can do
```bash
az group delete -n ${USER}-foo
```

# Scale sets

Scale sets are the preferred way to use one or more machines.  You can launch a bunch of machines from the same image and scale them up/down.  

Make sure you have an SSH key.  I assume the public key is in `~/.ssh/id_rsa.pub`.  

Create a scale set.  This one launches with 2 nodes.  Get ``azurehacks`` from https://github.com/kpu/azurehacks .  Choose your instance type, such as ``Standard_NV6`` for a GPU or ``Standard_H16`` for a 16-core machine.  
```bash
azurehacks/vmss_create.sh --resource-group ${USER}-foo \
  --name ${USER}-scale --ssh-key-value ~/.ssh/id_rsa.pub \ 
  --instance-count 2 --vm-sku Standard_H16 \
  -l westus2 \
  --image /subscriptions/$(cut -d \" -f 6 ~/.azure/azureProfile.json)/resourceGroups/heafield-imaging/providers/Microsoft.Compute/images/20171111-westus2
```
The region appears twice: `-l westus2` and the image ends with `20171111-westus2`.  The base image has to be in the same region as the place you launch your VM (otherwise you will get a message `The template deployment`... failed).  Other regions you where I've copied the base image are `eastus` and `southcentralus`.  If you want more choices than those options, see the section "Copying image to another region".  

This internally called (so you don't have to)
```bash
azurehacks/vmss_setup.sh --resource-group ${USER}-foo --name ${USER}-scale
```
which

1. Insecurely gets SSH host keys and adds them to your ``~/.ssh/known_hosts``.
2. Copies your ``~/.azure`` to the machines so they have command line access.
3. Installs ``delete`` and ``deallocate`` commands so you can stop them from inside.
4. Prints connection command lines.

As an aside: here's how to get the SSH connection information manually.  
```
az vmss list-instance-connection-info --resource-group ${USER}-foo --name ${USER}-scale --output tsv
```
Bizarrely, every machine has two independent numbers: the InstanceId and the SSH port number.  So far as we can tell, the InstanceId is used for the hostname, for killing individual machines, and for status updates.  The SSH port number is literally only used for SSH.  Here's how to get the correspondence between the two.  
```bash
#Notice LB at the end of the scaleset name!
az network lb show --resource-group ${USER}-foo --name ${USER}-scaleLB -o json |egrep '\"(name\": \".*LBNatPool\.|frontendPort\")'
```

To list all the nodes you have:
```bash
az vmss list-instances --resource-group ${USER}-foo --name ${USER}-scale -o table
```

Notice InstanceId appears in the first column.  

There's two ways to take down a node: ``deallocate`` or ``delete``.  Neither state charges us money for compute.  ``deallocate`` will keep the root filesystem state and you can start it later (we will be charged for disk).  Annoyingly, it will continue to appear in SSH connection information.  ``delete`` will delete the root filesystem of that node, it will no longer show up in the list, and you won't be able to start it again.  

If you ran ``vmss_setup.sh``, then you can just SSH into the node and literally run ``deallocate`` or ``delete``.  **Therefore I recommend that you put ``deallocate`` or ``delete`` at the end of your job script.**
```bash
#From inside VM
delete
```

This system isn't foolproof and, in fact, command line tokens can expire if unused for too long.  So please still monitor your machines.  

Or via the command line tool
```bash  
#Warning: the InstanceId is not the same as the port number.  
az vmss delete-instances --resource-group ${USER}-foo --name ${USER}-scale --instance-ids 2
```
To resume a deallocated node, use start:
```bash
az vmss start --resource-group ${USER}-foo --name ${USER}-scale --instance-ids 2
```
To add more machines:
```bash
#Warning: if you specify a lower capacity, then it will pick some to kill for you.
az vmss scale --resource-group ${USER}-foo --name ${USER}-scale --new-capacity 3
azurehacks/vmss_setup.sh --resource-group ${USER}-foo --name ${USER}-scale
```

To delete the whole scale set:
```bash
az vmss delete --resource-group ${USER}-foo --name ${USER}-scale
```

# Launching a single machine

Prefer scale sets instead.  We have a quota of IP addresses.  A scale set takes one IP address regardless of the number of machines.  A single machine takes up an IP address for itself.  

Edit this command.  You probably want to change the hostname.  Notice I've also configured the user name to match your current login (but you might need to change it to 6 characters minimum length).  You should change the ssh key location, which can either be a file or just the entire contents of the id_rsa.pub file.  
```bash
az vm create --resource-group ${USER}-foo --name hostname \
  --storage-sku Standard_LRS --size Standard_NV6 \
  --admin-username $USER --ssh-key-value ~/.ssh/id_rsa.pub \
  --image /subscriptions/$(cut -d \" -f 6 ~/.azure/azureProfile.json)/resourceGroups/heafield-imaging/providers/Microsoft.Compute/images/base20171026
```

That will take about a minute to run and then print a JSON object including a public IP address.  
```bash
ssh The_Public_IP_IT_Printed
```

You have sudo access.  

Deallocate the machine or we'll get charged for it.  **halt is not enough.**
```bash
az vm deallocate --resource-group ${USER}-foo --name hostname
```

You can start it again later like so
```bash
az vm start --resource-group ${USER}-foo --name hostname
```

If you don't ever need the machine again (i.e. all your files are on /share), clean up the resource group.  
```bash
az group delete -n ${USER}-foo
```

## Storage

Each machine is separate.  We've added a windows fileshare to the base image.  

* ``/`` which includes your home directory, is part of the VM image.  This will persist across starts and stops of the same VM.
* ``/share`` is a filesystem shared across the whole group.  But it's CIFS which means no symlinks and no chmod :-(.  Also, it's crazy slow.   
* ``/mnt`` is local to the machine it's running on.  This will go away when you leave the machine.  

### Blob storage

Blob storage is Microsoft's lamer version of S3.  You access it from the command line.  I created a storage account on the portal then did this.  Notice how the storage commands depend on ```AZURE_STORAGE_CONNECTION_STRING```.
```bash
az storage account show-connection-string -g ${USER}-foo -n mystorageaccount
#Copy the token it prints for connectionString
export AZURE_STORAGE_CONNECTION_STRING="the token it printed"
az storage container create --name test
#Assuming you have a local.txt and want to copy it to delme.txt
az storage blob upload --container-name test --file local.txt --name delme.txt
az storage blob list --container-name test --output table
az storage blob download --container-name test --name delme.txt --file tolocal.txt
```

## Software
There is software installed in ``/mt``

## Capturing a VM so you can copy it.  

You probably want to get software installed the way you like, then copy it.  

See https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-linux-capture-image?toc=%2fazure%2fvirtual-machines%2flinux%2ftoc.json .  If it doesn't work for you, make sure you're using a recent version of az.  The process deletes your home directory.  If you don't want it to do that, the first step is
```bash
sudo waagent -deprovision -force
```
(without the +user) in the guest.  If you leave your home directory there, any authorized SSH keys you setup will continue to work.  

## Copying image to another region
```bash
dest_region=eastus
image=base20171026
#Create a destination storage account
dest_group=${USER}-test
az group create -l $dest_region --name $dest_group
dest_storage=${USER}images #Must be globally unique. 
az storage account create -g $dest_group --name $dest_storage --sku Standard_LRS --kind Storage -l $dest_region
export AZURE_STORAGE_CONNECTION_STRING=$(az storage account show-connection-string -g $dest_group -n $dest_storage --query connectionString -o tsv)
az storage container create --name vhds

#Get the disk name from the image name
disk=$(az image show -g heafield-imaging -n $image --query storageProfile.osDisk.managedDisk.id -o tsv)
#Get a shared access signature
sas="$(az disk grant-access -g heafield-imaging --duration-in-seconds 3600 -n $(cut -d / -f 9 <<<$disk) --query accessSas -o tsv)"

#Copy!
#The file has to end with .vhd!
az storage blob copy start --source-uri "$sas" --destination-blob $image.vhd --destination-container vhds

#Wait for copy to complete
while sleep 2; do status=$(az storage blob show --container-name vhds -n $image.vhd --query properties.copy -o tsv); if [ $(cut -f 5 <<<"$status") == "pending" ]; then cut -f 5 <<<"$status"; else break; fi; done

#Wait here until the progress completes

az snapshot create -g $dest_group -n $image -l $dest_region --source https://${dest_storage}.blob.core.windows.net/vhds/$image.vhd
az image create -g $dest_group -n $image --os-type Linux --source /subscriptions/$(cut -d \" -f 6 ~/.azure/azureProfile.json)/resourceGroups/$dest_group/providers/Microsoft.Compute/snapshots/$image
```

# Admin info

## Creating Windows fileshares

```bash
export REGION=southcentralus
#Let's name the group after you.
export RESOURCE=$USER
az group create -l $REGION -n $RESOURCE
#Create some storage with the storage account named after you as well.
export STORAGE=$USER
az storage account create -l $REGION -n $STORAGE -g $RESOURCE --sku Standard_LRS
#Create a share named "share" under storage
az storage share create --name share --account-name $STORAGE
```

## Setup an Ubuntu server
```bash
az vm create -g $RESOURCE -n hostname_you_want --image Canonical:UbuntuServer:16.10:16.10.201701030  --ssh-key-value .ssh/id_rsa.pub
```
(To get one with GPUs, use the ``--size`` argument. For example, ``--size Standard_NC6`` will give you a VM with 1 GPU. And you need to make sure that it uses an appropriate storage (of type Standard_LRS). Adding ``--storage-sku Standard_LRS`` will get it to create a new one)

## From a raw Ubuntu image

Copy cudnn (you probably want to upgrade):
```bash
scp libcudnn5_5.1.5-1+cuda8.0_amd64.deb libcudnn5-dev_5.1.5-1+cuda8.0_amd64.deb cuda-repo-ubuntu1604_8.0.44-1_amd64.deb user@ip:
```
Install:
```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo apt autoremove
sudo dpkg -i libcudnn5_5.1.5-1+cuda8.0_amd64.deb libcudnn5-dev_5.1.5-1+cuda8.0_amd64.deb cuda-repo-ubuntu1604_8.0.44-1_amd64.deb
sudo apt-get install nvidia-385 nvidia-385-dev nvidia-cuda-dev nvidia-cuda-toolkit cmake libboost-all-dev libz-dev doxygen bc python-pip python-numpy python-numexpr cython python-tables unzip parallel google-perftools libgoogle-perftools-dev
```
Note that Ubuntu server 16.04 does not have a theano package.  

# Issues
## Connection Dropping
Put this in your ``~/.ssh/config`` file to avoid timeouts
```
 Host *
  ServerAliveInterval 60
```
## Cannot do git clone on the shared file system
If you see errors like this:
```
    error: chmod on /share/bhaddow/code/marian/marian-dev/.git/config.lock failed: Operation not permitted
```
when running `git clone` on the shared file systems, then adding `uid=1000,gid=1000` to the mount line in `/etc/fstab` and re-mounting should enable you to check out code.