# Implementing Network Security Groups and Application Security Groups in Azure

## Objective

In this project, I set up a secure virtual networking infrastructure in Azure. My goal was to use Network Security Groups (NSGs) to filter inbound and outbound traffic while leveraging Application Security Groups (ASGs) to logically group web and management servers. This setup enhances security and simplifies access control.

## Step 1: Creating the Virtual Network

*First, I needed to create a virtual network (VNet) that all the resources would be connected to.*

1. I signed in to the **Azure portal**.
2. In the search bar, I typed **Virtual networks** and selected it from the results.
3. I clicked **+ Create** to start a new virtual network.
4. On the **Basics** tab, I entered the following:
   - **Resource Group:** `AZ500LAB07`
   - **Name:** `myVirtualNetwork`
   - **Region:** `East US`
5. Next, I clicked **Next: IP Addresses** and set the **IPv4 address space** to `10.0.0.0/16`.
6. Then, I configured the **default subnet** by setting:
   - **Subnet name:** `default`
   - **Subnet address range:** `10.0.0.0/24`
7. Finally, I clicked **Save**, reviewed my settings, and selected **Create**.

## Step 2: Creating Application Security Groups (ASGs)

*With my virtual network in place, the next step was to create two **Application Security Groups (ASGs)**: one for my web servers and another for my management servers. These would help apply security rules efficiently.*

1. I searched for **Application security groups** in the Azure portal.
2. I clicked **+ Create** and entered:
   - **Resource Group:** `AZ500LAB07`
   - **Name:** `myAsgWebServers`
   - **Region:** `East US`
3. I clicked **Review + Create**, then **Create**.
4. I repeated the same process to create a second ASG:
   - **Name:** `myAsgMgmtServers`
   - **Purpose:** To group my management servers.

## Step 3: Creating a Network Security Group (NSG) and Associating It

*Now, I needed to create a **Network Security Group (NSG)** and associate it with my virtual network's subnet to enforce security rules.*

1. I searched for **Network security groups** and selected **+ Create**.
2. On the **Basics** tab, I entered:
   - **Resource Group:** `AZ500LAB07`
   - **Name:** `myNsg`
   - **Region:** `East US`
3. After clicking **Review + Create**, I confirmed my settings and hit **Create**.
4. Once deployed, I navigated to **myNsg**, went to **Subnets**, and clicked **+ Associate**.
5. I selected:
   - **Virtual network:** `myVirtualNetwork`
   - **Subnet:** `default`
6. I clicked **OK** to associate the NSG with the subnet.

## Step 4: Setting Up Inbound Security Rules

*Next, I needed to create inbound security rules to allow specific types of traffic to the web servers and management servers.*

### Allowing Web Traffic (HTTP/HTTPS)

1. I opened **myNsg**, selected **Inbound security rules**, and clicked **+ Add**.
2. I configured the rule as follows:
   - **Destination:** `Application security group` → `myAsgWebServers`
   - **Destination port ranges:** `80, 443`
   - **Protocol:** `TCP`
   - **Priority:** `100`
   - **Name:** `Allow-Web-All`
3. I clicked **Add** to apply the rule.

### Allowing RDP Traffic to Management Servers

1. I added another inbound security rule.
2. I configured it as follows:
   - **Destination:** `Application security group` → `myAsgMgmtServers`
   - **Destination port ranges:** `3389`
   - **Protocol:** `TCP`
   - **Priority:** `110`
   - **Name:** `Allow-RDP-All`
3. I clicked **Add** to save this rule.

## Step 5: Deploying Virtual Machines

*With security groups in place, I proceeded to deploy two virtual machines: one as a web server and the other as a management server.*

### Creating the Web Server VM

1. I searched for **Virtual machines** and selected **+ Create** → **Azure virtual machine**.
2. On the **Basics** tab, I entered:
   - **Resource Group:** `AZ500LAB07`
   - **Name:** `myVmWeb`
   - **Region:** `East US`
   - **Image:** `Windows Server 2022 Datacenter - x64 Gen2`
   - **Size:** `Standard D2s v3`
   - **Username:** `Student`
   - **Password:** *(Saved)*
   - **Public inbound ports:** `None`
3. I configured the **OS disk type** as **Standard HDD**, selected `myVirtualNetwork`, and left **NIC network security group** as `None`.
4. I reviewed my settings and clicked **Create**.

### Creating the Management Server VM

*I repeated the same process to create a second VM for management, with these differences:*

- **Name:** `myVMMgmt`
- **Same password as the web server**

## Step 6: Associating VMs with ASGs

*Now, I needed to assign each virtual machine to the correct **Application Security Group (ASG)**.*

### Assigning Web Server to ASG

1. I navigated to **myVmWeb**, clicked **Networking**, and selected **Network settings**.
2. Under **Application security groups**, I clicked **+ Add application security groups**.
3. I selected **myAsgWebServers**, then clicked **Save**.

### Assigning Management Server to ASG

1. I repeated the same process for **myVMMgmt**.
2. This time, I assigned it to **myAsgMgmtServers**.

## Step 7: Testing the Network Security Configuration

*With everything set up, I tested whether the security rules were working as expected.*

### Testing RDP Access to the Management Server

1. I went to **myVMMgmt**, clicked **Connect**, then **RDP**.
2. I downloaded the **RDP file**, opened it, and logged in with:
   - **Username:** `Student`
   - **Password:** *(Same as earlier)*
3. The connection was successful, confirming RDP access was properly configured.

### Testing HTTP Access to the Web Server

1. I navigated to **myVMWeb** and used **Run Command** → **RunPowerShellScript**.
2. I installed the IIS web server with:

   ```powershell
   Install-WindowsFeature -name Web-Server -IncludeManagementTools
   ```

3. I copied the **Public IP address** of `myVmWeb` and opened it in a browser.
4. The default **IIS welcome page** loaded, confirming web traffic was allowed.

## Step 8: Cleaning Up Resources

*To avoid unnecessary costs, I deleted all the resources I created.*

1. I opened **Cloud Shell** in the Azure portal.
2. I ran:

   ```powershell
   Remove-AzResourceGroup -Name "AZ500LAB07" -Force -AsJob
   ```

3. This removed all project-related resources.

## Final Thoughts

This project was a hands on way to apply security best practices in Azure. By using NSGs and ASGs, I was able to control traffic flow and secure my virtual machines. The setup was tested and worked as expected, making it a great demonstration of real world Azure security concepts.

I hit a bump in the road with RDP because I didn't have the RemoteApp and Desktop Connections installed on my personal computer.
