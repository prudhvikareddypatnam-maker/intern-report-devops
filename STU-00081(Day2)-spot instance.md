# **Day (2): Launching an spot Instance Using AWS Management Console** 

### **Submitted by** 

Name: P. Prudhvika Reddy 

Roll Number: STU-00081 

## **Abstract** 

Amazon Web Services (AWS) is a cloud computing platform that provides various services over the internet. This practical report focuses on launching an Amazon EC2 Spot Instance using the AWS Management Console. EC2 Spot Instances allow users to utilize unused AWS computing resources at a lower cost compared to On-Demand Instances. 

The experiment involves selecting an Amazon Machine Image (AMI), choosing an instance type, creating a key pair, configuring network and storage settings, and launching a Spot Instance. After launching the instance, SSH is used through Git Bash to establish a secure connection to the remote Linux server. 

Various Linux commands are executed to understand directory navigation, file creation, file management, searching, user management, and file permissions. This practical provides hands-on experience with AWS cloud infrastructure, EC2 instance management, Linux commands, and secure remote access. 

# **Introduction to AWS** 

Amazon Web Services (AWS) is a cloud computing platform provided by Amazon. It offers computing power, storage, databases, networking, security and other services through the internet. Instead of purchasing and maintaining physical servers, users can rent computing resources from AWS based on their requirements. 

|**AWS Service**|**Purpose**|
|---|---|
|EC2|Virtual servers|
|S3|Object storage|
|RDS|Managed databases|
|IAM|Identity and access management|
|VPC|Virtual networking|
|Lambda|Serverless computing|



## **Theory of Amazon EC2 Spot Instances** 

Amazon EC2 Spot Instances are a type of virtual server provided by Amazon Web Services (AWS) that allows users to utilize unused EC2 computing capacity at a significantly lower cost compared to On-Demand Instances. 

Spot Instances are suitable for applications that can tolerate interruptions, such as batch processing, testing, development, data analysis, and other flexible workloads. 

AWS provides Spot Instances based on the availability of unused computing resources. When AWS requires the capacity back, it can interrupt the Spot Instance. Therefore, users should save important data and design applications to handle interruptions. 

## **Step-by-Step Spot Instance Launching Procedure** 

# **Step 1: Login to AWS and Open EC2 Dashboard** 

## **Step 1: Open AWS Management Console** 

1. Open Google Chrome or any web browser. 

- <u>.</u> 

- 2. Visit <u>https://console.aws.amazon.com/</u> 

3. Sign in using your AWS account credentials. 

4. After successful login, the AWS Management Console dashboard will appear. 

## **Step 2: Search for EC2** 

1. Locate the search bar at the top of the dashboard. 

2. Type **EC2** in the search bar. 



<!-- Start of picture text -->
8Free Cloud Computing Services �Console Home | Console Home X Ask Gemini à ×<br>C eu-north-1.console.aws.amazon.com/console/home?nc2=h_si&sc_channel=ps&src=header-signin&trk=011f28e3-1dfa-405d-894f-3e05b14038a6&r.. Q ☆<br>aws QSearch [Alt+S] ③ 向 Europe (Stockholm) reddy prudhvika (250899365437)reddy%20prudhvika<br>日 ①<br>Give your coding agent current AwS knowledge and safe resource access ×<br>Agent Toolkit for AWS L provides up-to-date documentation, tested procedures, and IAM guardrails configured through a single setup prompt in your IDE.<br>Get setup prompt Free | Works with Kiro, Claude Code, Codex and more<br>Console Home Info Reset to default layout Add widgets<br>Recently visited Info All services : Cost and usage Info<br>EC2<br>VPC<br>53<br>IAM<br>Data unavailable<br>You must have Cost Explorer enabled to view your cost and usage data.<br>CloudShell Agent Toolkit for AWS Feedback Console Mobile App ©2026, Amazon Web Services,Inc. or its affliates. Privacy Terms Cookie preferences<br>Mostly sunny20℃ Q Search ENGIN G 12-12-202610:27<br>3. Select Elastic Compute Cloud (EC2) from the search results.<br>4. The EC2 Dashboard will open.<br>8 Free Cloud Computing Services X Console Home | Console Home + Ask Gemini à<br>C eu-north-1.console.aws.amazon.com/console/home?nc2=h_si&sc_channel=ps&src=header-signin&trk=011f28e3-1dfa-405d-894f-3e05b14038a6&.. Q ☆<br>aws Q e2c Ask AWS assistant ③ Europe (Stockholm)▼ reddy prudhvika (250899365437)reddy%20prudhvika<br>日 Services Show more ①<br>Give your  Services EC2 ☆ ×<br>Agent Toolkit DocumentationFeatures Virtual Servers in the Cloud<br>Get setup p Knowledge articles<br>Dashboard Launch templatesInstances Spot Instance requests Savings plans<br>Marketplace<br>Blog posts<br>Console H Tutorials EC2 Image Builder ☆ o default layout Add widgets<br>Events A managed service to automate build, customize and deploy OS images<br>Recentl<br>MediaConvert ☆<br>EC2<br>Convert file-based content for broadcast and multiscreen delivery<br>VPC<br>S3 Features Show more<br>IAM helpful?Were these results EC2 InstancesCloudWatch feature<br>Yes  No<br>FC2 Resource Health ur cost and usage data.<br>https://eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Home: ©2026, Amazon Web Services, Inc. or its affliates. Privacy Terms Cookie preferences<br>Mostly sunny20℃ QSearch ENGIN G 12-12-202610:25<br><!-- End of picture text -->

## **Step 3: Select Launch Instance** 

1. Locate the Launch instance option. 

2. Click on the **Launch instance** button. 



<!-- Start of picture text -->
8 Free Cloud Computing Services Instances | EC2 |eu-north-1 x Ask Gemini à<br>← ← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Instances: Q ☆<br>aws QSearch [Alt+S] Europe (Stockholm)▼ reddy prudhvika (250899365437)<br>reddy%20prudhvika<br>EC2  /Instances<br>EC2 < Instances (5) Info less than a minute agoLast updated Connect  Instance state Actions Launchinstances<br>Saved filter sets<br>Dashboard Choose filter set Q Filter Instance by attribute or tag (case-sensitive) 1<br>AWS Global View L<br>Name  Instance ID Instance state △ Instance type △ Status check Availability Zone 4 Public IPv4 DNS<br>Events<br>vpc1-my i-00318891bbb08341d  Stopped ④Q t3.micro eu-north-1a<br> Instances devp-snten I-05c717810f9e3d106 © Stopped Q t3.micro eu-north-1b<br>Instances spot-inten i-0e142ed9e15c5c6f4  Stopped ④Q t3.micro eu-north-1b<br>Instance Types vpc-inten i-05b6987617f5dd386  Stopped ④Q t3.micro eu-north-1b<br>Launch Templates<br>Spot Requests All instances V<br>Savings Plans<br>Reserved Instances Instance alarm states Service health Health events affecting EC2 instances<br>Dedicated Hosts<br>In alarm EC2 service status Open events<br>Capacity Reservations © None © Operating normally ©None<br>UltraServersNew<br>Upcoming events<br>Capacity ManagerNew © None<br> Images Viow in ClaudWatch A Viow Canuden Waalth Darhhaard A Wiow Awe Woalth DaohhoardA<br>CloudShell Agent Toolkit for AWS Feedback  Console Mobile App © 2026, Amazon Web Services, Inc. or itsaffiliates. Privacy Terms Cookie preferences<br>20℃Mostly sunny Q Search ENGIN 甲 12-12-202610:33<br>3. The instance configuration page will appear.<br>Free Cloud Computing Services X Launch an instance | EC2 | eu-n X + Ask Gemini a ×<br>← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Launchlnstances: Q ☆<br>aws Search [Alt+S] Europe (Stockholm) reddy prudhvika (250899365437)reddy%20prudhvika<br>日 EC2 / Instances / Launch aninstance<br>It seems like you may be newto launching instances in EC2. Take a walkthrough to learn about EC2, how to launch instances and about best practices ×<br>Take a walkthrough Do not show me this message again.<br>Launch an instance Info<br>Amazon EC2 allows you to create virtual machines, or instances, that run on the AwS Cloud. Quickly get started by following the simple steps below.  Summary<br>Number of instances Info<br>Name and tags Info<br>Name<br>Software Image (AMI)<br>e.g. My Web Server Add additional tags Amazon Linux 2023 AMI 2023.12...read more<br>ami-0f53bc3455039192a<br>Virtual server type (instance type)<br>Application and OS Images (Amazon Machine Image) Info t3.micro<br>An AMI contains the operating system, application server, and applications for your instance. If you don't see a suitable AMI below, use the Firewall (security group)<br>search field or choose Browse more AMIs. New security group<br>Q Search our full catalog including 1000s of application and OS images Storage (volumes)<br>1 volume(s) - 8 GiB<br>Recents Quick Start<br>Canenl<br>CloudShell Agent Toolkit for AWS Feedback Console Mobile App © 2026, Amazon Web Services, Inc. or its affiliates. Privacy Terms Cookie preferences<br>Mostly sunny20℃ Search ENGIN G 物 12-12-202610:29<br><!-- End of picture text -->

## **Step 2: Configure Instance Name and Select AMI** 

### **Step 4: Enter Instance Name** 

### 1. Locate the **Name and tags** section. 

2. Enter a suitable name for your instance. 

3. For example, My-First-EC2-Instance. 

4. The name helps identify the instance easily in the EC2 dashboard 



<!-- Start of picture text -->
Free Cloud Computing Services x Launch an instance | EC2 | eu-n Ask Gemini<br>← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Launchlnstances: Q ☆<br>reddy prudhvika (250899365437)<br>aws Search [Alt+S] 章 Europe (Stockholm)▼ reddy%20prudhvika<br> EC2 / Instances / Launch an instance ① &<br>Take a walkthrough Do not show me this message again.<br>Launch an instance Info<br> Summary<br>Amazon EC2 allows you to create virtual machines, or instances, that run on the AWS Cloud. Quickly get started by following the simple steps below.<br>Number of instances Info<br>Name and tags Info<br>Name<br>Software Image (AMI)<br>My-First-EC2-Instance Add additional tags Amazon Linux 2023 AMI 2023.12...read more<br>ami-0f53bc3455039192a<br>Virtual server type (instance type)<br>Application and OS Images (Amazon Machine Image)Info t3.micro<br>An AMI contains the operating system, application server, and applications for your Instance. If you don't see a suitable AMI below, use thesearch field or choose Browse more AMIs. Firewall (security group)New security group<br>Q Search our full catalog including 1000s of application and OS images Storage (volumes)<br>1 volume(s) - 8 GiB<br>Recents Quick Start<br>Cancel Launch instance<br>Amazon macOS Ubuntu Windows Red Hat SUSE Linux Debian<br>Limam Preview code<br>CloudShellAgent Toolkit for AWS Feedback Console Mobile App © 2026, Amazon Web Services, Inc. or its affilates. Privacy Terms Cookie preferences<br>Mostly sunny20℃ Q Search ENGIN 12-12-202610:48<br><!-- End of picture text -->

**Step 5: Select Amazon Machine Image (AMI)** 

1. Locate the **Application and OS Images** section. 

2. Select the **Quick Start** option. 

3. Choose an operating system such as Ubuntu. 

4. Select an appropriate AMI. 

5. Check the eligibility and pricing information before selecting it. 



<!-- Start of picture text -->
Free Cloud Computing Services 回Launch an instance | EC2 | eu-n: × + Ask Gemini ×<br>← C 0- eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Launchlnstances: Q ☆<br>aws O. Search [Alt+S] Europe (Stockholm)▼ reddy prudhvika (250899365437)reddy%20prudhvika<br>日EC2 / Instances / Launch an instance ① &<br>Application and OS Images (Amazon Machine Image) Info<br> Summary<br>An AMI contains the operating system, application server, and applications for your instance. If you don't see a suitable AMI below, use the<br>search field or choose Browse more AMIs. Number of instances Info<br>1<br>O Search our full catalog including 1000s of application and OS images<br>Software Image (AMI)<br>Recents Quick Start Canonical, Ubuntu, 26.04, amd6...read more<br>ami-040bf97b1644734d8<br>AmazonLnunx macOS Ubuntu Windows Red Hat SUSE Linux Debian Browse more AMIs Virtual server type (instance type)t3.micro<br>aws Mac Ubuntu Microsoft RedHat SUSE debian Including AMIs from AWS,Marketplace and theCommunity New security groupFirewall (security group)<br>Amazon Machine Image (AMI) 1 volume(s) - 8 GiBStorage (volumes)<br>Ubuntu Server 26.04 LTS (HVM), SSD Volume Type Free tier eligible<br>ami-040bf97b1644734d8 (64-bit (x86))/ ami-0e405ded20b1ece20 (64-bit (Arm))<br>Virtualization: hvmENA enabled: true Root device type: ebs Cancel Launch instance<br>Description Preview code<br>Ubuntu Server 26.04 LTS (HVM),EBS General Purpose (SSD) Volume Type. Support available from Canonical<br>(http://www.ubuntu.com/cloud/services).<br>CloudShell Agent Toolkit for AWS Feedback Console Mobile App © 2026, Amazon Web Services, Inc. or its affiliates. Privacy Terms Cookie preferences<br>20℃ ENG 10:50<br>Mostly sunny QSearch IN 12-12-2026<br><!-- End of picture text -->

### **Step 3: Select Instance Type and Create Key Pair** 

### **Step 6: Select Instance Type** 

1. Locate the **Instance type** section. 

2. View the available instance types. 

3. Select an instance type according to your requirements. 

4. For a small practical experiment, select an eligible small instance type if available. 

5. Review its processor, memory and pricing details. 



<!-- Start of picture text -->
8Free Cloud Computing Services Launch an instance | EC2 | eu-n: + Ask Gemini o ×<br>← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Launchlnstances: Q ☆<br>aws Q Search [Alt+S] @ Europe (Stockholm) reddy prudhvika (250899365437)reddy%20prudhvika<br>日EC2 / Instances / Launch aninstance<br>Instance type Info I Get advice  Summary<br>Instance type Number of instances Info<br>t3.small Free tier eligible<br>2 vCPU2 GiB MemoryCurrent generation: true<br>On-Demand Ubuntu Pro base pricing: 0.0251 USD per Hour All generations<br>On-Demand SUSE base pricing: 0.0526 USD per Hour Software Image (AMI)<br>On-Demand Linux base pricing: 0.0216 USD per HourOn-Demand Windows base pricing: 0.04 USD per Hour Compare instance types Canonical, Ubuntu, 26.04, amd6...read moreami-040bf97b1644734d8<br>Additional costs apply for AMIs with pre-installed software Virtual server type (instance type)<br>t3.small<br>Key pair (login) Info Firewall (security group)New security group<br>You can use a key pair to securely connect to your instance. Ensure that you have access to the selected key pair before you launch the<br>instance. Storage (volumes)<br>1 volume(s) - 8 GIB<br>Key pair name - required<br>Select  Create new key pair Cancel Launchinstance<br>Preview code<br>Network settings Info Edit<br>CloudShell Agent Toolkit for AWS Feedback  Console Mobile App © 2026, Amazon Web Services, Inc. or its affiliates. Privacy Terms Cookie preferences<br>20C ENG 10:52<br>Mostly sunny 田 QSearch IN 12-12-2026<br><!-- End of picture text -->

### **step 7: Create a Key Pair** 

1. Navigate to the **Key pair** section. 

2. Click **Create new key pair** . 



<!-- Start of picture text -->
Free Cloud Computing Services 国 Launch an instance | EC2 | eu-nc Ask Gemini<br>C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Launchlnstances: Q ☆<br>aws QSearch [Alt+S] Europe (Stockholm) e(et8)( a reddy%20prudhvika<br>EC2 / Instances / Launch an instance ①<br>Key pair (login) Info  Summary<br>You can use a key pair to securely connect to your Instance. Ensure that you have access to the selected key pair before you launch the Number of instances Info<br>instance. 1<br>Key pair name - required<br>Select Create new key pair Software Image (AMI)Canonical, Ubuntu, 26.04, amd6...read more<br>ami-040bf97b1644734d8<br>Virtual server type (instance type)<br>Network settings Info Edit t3.small<br>NetworkInfo Firewall (security group)<br>vpc-0bd141ed54e1e88df New security group<br>Subnet Info Storage (volumes)<br>No preference (Default subnet in any availability zone) 1 volume(s) - 8 GiB<br>Auto-assign public IP Info<br>Enable Cancel Launch instance<br>Firewall (security groups) Info Preview code<br>A security group is a set of firewall rules that control the traffic for your instance. Add rules to allow specific traffic to reach your instance.<br>Create security aroun Select existina securitv aroun<br>CloudShell Agent Toolkit for AWS Feedback  Console Mobile App © 2026, Amazon Web Services, Inc.or it affiliates. Privacy Terms Cookie preferences<br>20℃ ENG 10:57<br>Mostly sunny Q Search IN 12-12-2026<br><!-- End of picture text -->

3. Enter a suitable key pair name. 

4. Select the key pair type, such as RSA. 

5. Select the private key file format, such as .pem for OpenSSH. 

6. Click **Create key pair** . 

7. The private key file will be downloaded automatically. 



<!-- Start of picture text -->
Free Cloud Computing Services 回Launch an instance | EC2 | eu-n: + Ask Gemini<br>← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Launchlnstances: Q ☆<br>aws Q Search [Alt+S] Europe (Stockholm)▼ reddy%20prudhvika<br>日EC2 / Instances / Launch an instance ① &<br>Create key pair X<br> Key pair (login) Info Key pair name Summary<br>you to mect to your instance securely. iber ofinstances Info<br>You can use a key palr to securely connect to your Instan<br>instance. keyl<br>nclude up to 255 ASCII characters. It can't include leading railing spaces.<br>Key pair name -required<br>Key pair type ware Image (AMI)<br>Select<br>RSA ED25519<br>RSA encrypted private and public key pair ED25519 encrypted private and public key<br>pair<br>Network settings Info<br>Private key file format<br>Network Info<br>vpc-0bd141ed54e1e88df For use with OpenSSH.pem<br>SubnetInfo .ppkFor use with PuTTY<br>No preference (Default subnet in any availability zone) Snipping Tool ×<br>Auto-assign public IP Info When prompted, store the private key in a secure and accessible location on<br>Enable your computer. You will need it later to connect to your instance. Learn more L Screenshot copied to clipboard<br>Automatically saved to screenshots folder.<br>Firewall (security groups)<br>Cancel Create key pair<br>Markup and share<br>CloudShell Agent Toolkit for AWS Feedback  Console Mobile App © 2026, Amazon Web<br>Mostly sunny20℃ 日 QSearch ENGIN 12-12-202610:55<br>Step 4: Configure Network and Storage Settings<br>Step 8: Configure Network Settings<br>1. Locate the  Network settings  section.<br>2. In Firewall (security group) Click on Create or select a security group.<br>3. Click on Allow SSH traffic from it will helps you connect to yor instance.<br>8Free Cloud Computing Services 回Launch an instance | EC2 | eu-n: X + Ask Gemini<br>← C eunnn#--oc..s..-oces Q ☆<br>awS searh [Alt+S] Europe (Stockholm) reddy prudhvika (250899365437)reddy%20prudhvika<br>日EC2 / Instances / Launch an instance ①<br>Network settings Edit  Summary<br>Network Info Number of instances Info<br>vpc-0bd141ed54e1e88df 1<br>SubnetInfo<br>No preference (Default subnet in any availability zone) Software Image (AMI)<br>Canonical, Ubuntu, 26.04, amd6...read more<br>Auto-assign public IP Info ami-040bf97b1644734d8<br>Enable<br>Virtual server type (instance type)<br>Firewall (security groups) Info t3.small<br>the traffic for your instance. Add rules to allow specific traffic to reach your instance.<br>Create security group Select existing security group Firewall (security group)<br>New security group<br>Well create a new security group called launch-wizard-6' with the following rules:<br>Storage (volumes)<br>VAllow SSH traffic from Anywhere 1 volume(s) - 8 GiB<br>Helps you connect to your instance 0.0.0.0/0<br>Allow HTTPS traffic from the internet<br>To set up an endpoint, for example when creating a web server Cancel Launch instance<br>Allow HTTP traffic from the internet Preview code<br>To set up an endpoint, for example when creating a web server<br>CloudShell Agent Toolkit for AWS Feedback Console Mobile App © 2026, Amazon Web Services, Inc.orit affiliates. Privacy Terms Cookie preferences<br>Mostly sunny20℃ Q Search ENGIN 12-12-202611:12<br><!-- End of picture text -->

### **Step 9: Configure Storage** 

1. Locate the Configure storage section. 

2. Review the default storage volume. 

3. Select the required volume size. 



<!-- Start of picture text -->
8Free Cloud Computing Services X 国Launch an instance | EC2 | eu-nc + Ask Gemini<br>C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Launchlnstances: Q ☆<br>awS searh [Alt+S] Europe (Stockholm) reddy prudhvika (250899365437)reddy%20prudhvika<br>日EC2 / Instances / Launch an instance ①<br> Summary<br>Configure storage Info Advanced Number of instances Info<br>80 GiB gp3 Root volume, 3000 IOPS, Not encrypted<br>Software Image (AMI)<br>Add new volume Canonical, Urbuntu, 26.04, amd6...read more<br>ami-040bf97b1644734d8<br>The selected AMI contains instance store volumes, however the instance does not allow any instance store volumes. None of the instance<br>store volumes from the AMI will be accessible from the instance Virtual server type (instance type)<br>t3.small<br>①Click refresh to view backup information C<br>The tags that you assign determine whether the instance will be backed up by any Data Lifecycle Firewall (security group)<br>Manager policies. New security group<br>File systems Storage (volumes)<br>1 volume(s) - 80 GiB<br>S3 Files - new EFS<br>Cancel Launch instance<br>FSx None<br>Preview code<br>CloudShell Agent Toolkit for AWS Feedback Console Mobile App ©2026,Amazon Web Services,Inc.or its affiliates. Privacy Terms Cookie preferences<br>Mostly sunny20℃ Q Search ENGIN 12-12-202611:18<br><!-- End of picture text -->

**Step 7: Configure Spot Instance** 

1. Expand **Advanced details** . 

2. Find the Purchasing option section. 

3. Select **Request Spot Instances** . 

4. Review the Spot request configuration. 

5. Select the appropriate request type and interruption behavior. 

6. Check the maximum price settings if you choose to customize them. 

Note: use default Spot configuration 



<!-- Start of picture text -->
Free Cloud Computing Services 回Launch an instance | EC2 | eu-n:x + Ask Gemini<br>← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Launchlnstances: o ☆<br>aws Q Search [Alt+S] Europe (Stockholm)▼ e(e)( () reddy%20prudhvika<br>日 EC2/ Instances Launch an instance ①<br>80 GIB εd5 Root volume, 3000 IOPS, Not encrypted  Summary<br>Number of instances Info<br>Add new volume<br>The selected AMI contains instance store volumes, however the instance does not allow any instance store volumes. None of the instance<br>store volumes from the AMI will be accessible from the instance Software Image (AMI)<br>Canonical, Ubuntu, 26.04, amd6...read more<br> Click refresh to view backup information C ami-040bf97b1644734d8<br>Manager policies.The tags that you assign determine whether the instance will be backed up by any Data Lifecycle t3.microVirtual server type (instance type)<br>File systems Firewall (security group)<br>New security group<br>S3 Files - new EFS Storage (volumes)<br>1 volume(s) - 80 GiB<br>FSx None<br>Cancel Launch instance<br>Advanced details Info Preview code<br>CloudShell Agent Toolkit for AWS Feedback  Console Mobile App © 2026, Amazon Web Services, Inc. or its afiliates. Privacy Terms Cookie preferences<br>Mostly sunny30℃ Search ENGIN d 12-12-202617:20<br>8Free Cloud Computing Services 国Launch an instance | EC2 | eu-n( + Ask Gemini<br>← C eunnn#--oc..s..-oces o ☆<br>aws searh [Alt+S] Europe (Stockholm) reddy prudhvika (250899365437)reddy%20prudhvika<br>日EC2 / Instances / Launch an instance ①<br>Instance bandwidth configuration Info ▲<br>Select  Summary<br>Number of instances Info<br>Purchasing option Info 1<br>None<br>If you don't select a purchasing option, your instance launches as an On-Demand Instance by default<br>Capacity Blocks Software Image (AMI)<br>Launch instances for your active capacity blocks Canonical, Ubuntu, 26.04, amd6...read more<br>Interruptible Capacity Reservations ami-040bf97b1644734d8<br>Launch instances for your interruptible Capacity Reservations<br>Virtual server type (instance type)<br>Spot Instances t3.micro<br>Request Spot Instances at the Spot price, capped at the On-D<br>Customize Spot instance options Firewall (security group)<br>New security group<br>Capacity reservation Info<br>Select 1 volume(s) - 80 GiBStorage (volumes)<br>Tenancy Info<br>Select Cancel Launch instance<br>Preview code<br>RAM disk ID Info<br>Select<br>CloudShell Agent Toolkit for AWS Feedback  Console Mobile App © 2026, Amazon Web Services, Inc. or its ailiates. Privacy Terms Cookie preferences<br>Mostly sunny30℃ Q Search ENGIN d 12-12-202617:22<br><!-- End of picture text -->

### **Step 8: Review and Launch** 

1. Review all the selected configurations. 

2. Verify the AMI, instance type, key pair and network settings. 

3. Click **Launch instance** . 

4. Wait for AWS to process the Spot request. 



<!-- Start of picture text -->
Free Cloud Computing Services 回Launch an instance | EC2 | eu-n: X + Ask Gemini<br>← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Launchlnstances: o ☆<br>aws Q Search [Alt+S] Europe (Stockholm) reddy%20prudhvika<br>日EC2 / Instances / Launch an instance<br>For V2 requests, you must include a sesslon token in all Instance metadata  Summary<br>break.requests. Applications or agents that use V1 for instance metadata access will Number of instances Info<br>1<br>Metadata response hop limit Info<br>2 Canonical, Urbuntu, 26.04, amd6...read moreSoftware Image (AMI)<br>ami-040bf97b1644734d8<br>Allow tags in metadata Info<br>Select Virtual server type (instance type)<br>t3.micro<br>User data-optional Info Firewall (security group)<br>Upload a file with your user data or enter it in the field. New security group<br>不Choose file<br>Storage (volumes)<br>1 volume(s) - 80 GiB<br>Cancel Launch instance<br>CloudShell Agent Toolkit for AWS Feedback  Console Mobile App © 2026, Amazon Web Services, Inc.orit affiliates. Privacy Terms Cookie preferences<br>Mostly sunny30℃ Search ENGIN d0 12-12-202617:24<br>8Free Cloud Computing Services 国Instances | EC2 | eu-north-1 Connect to instance | EC2 | eu-n + Ask Gemini<br>← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Instances: o ☆<br>aws earh [Alt+S] Europe (Stockholm) re)( (7) reddy%20prudhvika<br>EC2 / Instances<br>EC2 Instances (1/11) Info 1 minute agoLast updated Connect L Instance state Actions Launch instances<br>Saved filter sets<br>Dashboard Choose filter set Q Filter Instance by attribute or tag (case-sensitive) 1<br>AWS Global View<br>Events Name  l-0cb7eb12219d1c44cInstance ID Instance state Stopped △ Instance typet3.micro △ Status check Availability Zoneeu-north-1b Public IPv4 DNS<br>Instances my-first-ec2-ins... i-08b8956b769b42fa8 © Running Q t3.micro © 3/3 checks passed. eu-north-1b ec2-13-51-160-1<br>Instances 1-057d55676e042b1de t3.micro eu-rou-na<br>Instance Types<br>Launch Templates<br>Spot Requests i-0cb7eb12219d1c44c V<br>Savings Plans<br>Reserved Instances Details Status and alarms Monitoring Security Networking Storage Tags<br>Dedicated Hosts<br> Instance summary Info<br>Capacity Reservations<br>Instance ID Public IPv4 address Private IPv4 addresses<br>UltraServersNew i-0cb7eb12219d1c44c 172.31.42.103<br>Capacity Manager New IPv6 address Instance state Public DNS<br> Images  Stopped<br>https://eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Spotlnstances: © 2026, Amazon Web Services, Inc.orit affiliates. Privacy Terms Cookie preferences<br>Mostly sunny30℃ 日 Q Search ENGIN d 12-12-202617:29<br><!-- End of picture text -->

### **Step 9: Verify the Spot Instance** 

1. Open EC2 → Instances. 

2. Find your instance. 

3. Check the instance state. 

4. Confirm that it is running. 

5. Open the Details tab and verify that Instance lifecycle is spot. 



<!-- Start of picture text -->
8Free Cloud Computing Services L回Spot Requests | EC2 | eu-north Connect to instance | EC2 | eu-n + Ask Gemini ×<br>← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#SpotInstances: Q ☆<br>aws Search [Alt+s] Europe (Stockholm)▼ reddy prudhvika (250899365437)redlka<br>EC2 / Spot Requests 5<br>EC2 Spot Requests (1/2) Pricing history Actions  Create Spot Fleet request<br>Dashboard Q Search for requests 1<br>AWS Global ViewL Request ID Request type Instance t... A State 4 Capacity △ Status Persistence Created<br>Events 511-91511a20 instance ts.miero paaisisian<br> Instances sir-vzar1pag instance t3.micro ©active i-08b8956... fulfilled one-time 5 minutes ago<br>Instances<br>Instance Types<br>Launch Templates<br>Spot Requests sir-vzqr1pqg V<br>Savings Plans Description Tags<br>Reserved Instances<br>Dedicated Hosts<br>Request ID Status Subnet<br>Capacity Reservations sir-vzqr1pqg fulfilled subnet-0450d88d36f543c37<br>UltraServersNew<br>Capacity Manager New Max price$0.011 EBS-optimizedno Linux/UNIXProduct description<br> Images Reauest tvne Monitorina Availahilitv 7one<br>CloudShell Agent Toolkit for AWS Feedback Console Mobile App © 2026, Amazon Web Services, Inc. or its affiliates. Privacy Terms Cookie preferences<br>Mostly sunny3.0C Search ENGIN d 12-12-202617:30<br><!-- End of picture text -->

### **Connecting to the Spot Instance Using Git Bash** 

After launching the instance, connect to it using SSH. 

### **Step 1: Open Git Bash** 

- Open Git Bash on your Windows computer. 

- Navigate to the folder containing your downloaded .pem file. 



<!-- Start of picture text -->
Downloads + 0 ×<br>← → ↑ C Downloads 7 Search Downloads q<br>New 因 ↑↓Sort  View …<br>Custom Offic Name Date modified Type Size<br>OneNote Not<br>Pictures report.pem 12-12-2026 10:17 PEM File 1.63 KB View<br>Pictures devops 12-12-2026 10:18 File folder Sort by<br>PRUDHVIKA- Yesterday Group by<br>certification 11-12-2026 23:18 File folder Refresh<br>Apps Desktop 11-12-2026 23:00 File folder Customize this folder..<br>Attachments Earlier this week Paste<br>Desktop PuTTY Installer 09-12-2026 10:48 Application 794 KB X Open with Code<br>Documents Last week Open with Visual Studio file to preview.<br>Microsoft Co C_Essentials_1_certificate_26911a04h8-vjit-ac-in... 30-11-2026 12:58 Microsoft Edge PDF... 19KB Open Git GUI here<br>Earlier this year Open Git Bash here<br>New folder Antigravity-x64 30-09-2026 11:24 Application 156 MB Give access to<br>Pictures prudhvi photo 29-09-2026 16:00 JPEG File 640 KB New<br>Scans Bootstrapper 03-09-2026 21:13 Application 368 KB Properties<br>Videos DiscordSetup 26-07-2026 17:32 Application 102 MB<br>Downloads vs_SSMS 15-07-2026 20:16 Application 5.42 MB<br>Music WhatsApp Image 2026-07-07 at 10.28.23 PM (1) 08-07-2026 12:31 JPEG File 64.1 KB<br>03-07-2026 09:22 Annlication 624 MR<br>18 items<br>30℃Mostly sunny 日 QSearch ENGIN d 12-12-202618:44<br><!-- End of picture text -->



<!-- Start of picture text -->
MINGW64:/c/Users/Naresh/Downloads ā<br>Mostly sunny30℃ 日 QSearch ENGIN d0 12-12-202618:45<br><!-- End of picture text -->

### **Step 3: Connect using SSH** 



<!-- Start of picture text -->
Free Cloud Computing Servic X 回Instances | EC2 | eu-north-1 Connect to instance | EC2 | e Connect to instance | EC2 | e Ask Gemini<br>C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#ConnectTolnstance:instanceld=i-08b8956b769b42fa8 Q ☆<br>aws Search [Alt+S] Europe (Stockholm)▼ reddy prudhvika (250899365437) reddy%20prudhvika<br>日 EC2 / Instances / i-08b8956b769b42fa8 / Connect to instance<br>© Status: 3/3 checks passed<br>In web browser In SSH client<br>SSH info  Connect assist<br>SSH key pair assigned at launch Public DNS Username<br>report ec2-13-51-160-172.eu-north-1.compute.amazonaws.com ubuntu<br>How to connect<br>1. Open an SSH client<br>2. Locate or download your private key file<br>3. Ensure your key is not publicly viewable<br>回<br>4. Connect to your Instance using Its Public DNS<br>ssh -1 "report.pem" ubuntu@ec2-13-51-160-172.eu-north-1.compute.amazonaws.com 石<br>CloudShell Agent Toolkit for AWS Feedback Console Mobile App © 2026, Amazon Web Services, Iinc. or it affiliates. Privacy Terms Cookie preferences<br>Mostly sunny30℃ 田 Search ENGIN 12-12-202618:42<br><!-- End of picture text -->



<!-- Start of picture text -->
Free Cloud Computing Servic × Instances | EC2 | eu-north-1 Instances | EC2 | eu-north-1 Connect to instance | EC2 | e: Ask Gemini<br>← C eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Instances: o ☆<br>aws Q Search [Alt+S] Europe (Stockholm)▼ re(e) (7) reddy%20prudhvika<br>日 EC2 / Instances<br>EC2 < Instances (1/2)Info less than a minute agoLast updated Connect L Instance state Actions Launch instances<br>Saved filter sets<br>Dashboard Choose filter set Q Filter Instance by attribute or tag (case-sensitive) 1<br>AWS Global View<br>Events Name 0 △ Instance ID Instance state △ Instance type △ Status check Availability Zone △ Public IPv4 DNS<br>i-0cb7eb12219d1c44c  Stopped ④ Q t3.micro eu-north-1b<br> Instances my-first-ec2-ins... i-08b8956b769b42fa8 © Running Q t3.micro © 3/3 checks passed. eu-north-1b ec2-13-51-160-1<br>Instances<br>Instance Types<br>Launch Templates<br>Spot Requests i-08b8956b769b42fa8 (my-first-ec2-instance) V<br>Savings Plans<br>Reserved Instances Details Status and alarms Monitoring Security Networking Storage Tags<br>Dedicated HostsCapacity Reservations  Instance summary Info © Public IPv4 address copied<br>Instance ID Private IPv4 addresses<br>UltraServersNew i-08b8956b769b42fa8 13.51.160.172 | open address 172.31.39.41<br>Capacity ManagerNew<br>IPv6 address Instance state PublIc DNS<br> Images © Running 石 4<br>CloudShell Agent Toolkit for AWS Feedback  Console Mobile App © 2026, Amazon Web Services, Inc. or its affiliates. Privacy Terms Cookie preferences<br>Mostly sunny30℃ Search ENGIN d 12-12-202618:48<br>ubuntu@ip-172-31-39-41: ~<br>Naresh@PRUDHVIKA MINGW64 ~/Downloads (main)<br>chmod 400 "report.pem"<br>Naresh@PRUDHVIKA MINGW64 ~/Down1oads (main)<br>ssh -i "report.pem" ubuntu@13.51.160.172<br>we1come to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-1021-aws x86_64)<br>Documentation: https://docs.ubuntu.com<br>Manaent: https://landscape.canonical.com<br>support: https://ubuntu.com/pro<br>System information as of Sat Dec 12 13:23:14 UTC 2026<br>Usage of /:Swap usage:Memory usage:System load: 2.6% of 76.45GB0.026%0% Users loggedTemperature:Processes:IPv4 addressfor ens5: 172.31.39.41in: -273.1 c1150<br>Expanded Security Maintenance for Applications is not enabled.<br>0 updates can be applied immediately.<br>Enable ESM Apps to receive additional future security updates.<br>See https://ubuntu.com/esm or run: sudo pro status<br>The  e e e     re:<br>the exact distribution terms for each program are described in the<br>individual files in /usr/share/doc/*/copyright.<br>Ubuntu comes with ABSOLUTELY NO wARRANTY, to the extent permitted by<br>applicable law.<br>ubuntu@ip-172-31-39-41:~$<br>30℃Mostly sunny QSearch ENGIN Gd 12-12-202618:54<br><!-- End of picture text -->

### **Linux Commands** 

### **Basic directory commands** 

|**S.No. **|**Command **|**Explanation**|
|---|---|---|
|1|pwd|Displays the present working directory.|
|2|ls|Lists files and directories.|



|3|ls -a|Displays all files, including hidden files.|
|---|---|---|
|4|ls -l|Displays files with detailed information.|
|5|ls -la|Displays all files in detailed format.|
|6|cd ..|Moves to the parent directory.|
|7|cd ~|Moves to the user's home directory.|
|8|cd /|Moves to the root directory.|
|9|cd bin|Moves into the bin directory if available in the current location.|
|10|man pwd|Displays the manual for the pwd command.|





<!-- Start of picture text -->
ubuntu@ip-172-31-39-41:~<br>buntu@ip-172-31-39-41:-$ pwd<br>/hoe/uunt<br>uq :---t-s -a<br>ubuntue1p-172-31-39-41:-5 15<br>..bash_logout .bashrc .cache .profile .ssh<br>ubuntu@ip-172-31-39-41:-$ 1s<br>.bash_logout .bashrccache.profile .ssh<br>ubuntu@1p-172-31-39-41:/home$ pwd/home<br>ubuntu@ip-172-31-39-41:/home$ cd ~<br>ubuntue1p-172-31-39-41:-$ pwd/home/ubuntu<br> :4---t-s1<br>Mostly sunny30℃ QSearch ENGIN d 12-12-202618:57<br><!-- End of picture text -->

### **File creation and viewing commands** 

|**S.No. **|**Command**|**Explanation**|
|---|---|---|
|1|touch dev.txt|Creates an empty file.|
|2|ls|Lists files in the directory.|
|3|cat dev.txt|Displays file contents.|
|4|nano internship.txt|Opens a file in the Nano editor.|



|5|vi dev.txt|Opens a file in the Vi editor.|
|---|---|---|
|6|cat > demo.txt|Creates a file and accepts text input.|
|7|echo "Hello" > hello.txt|Writes text into a file, replacing existing content.|
|8|cat hello.txt|Displays the contents of the file.|
|9|touch text1 text2|Creates two empty files.|





<!-- Start of picture text -->
ubuntu@ip-172-31-39-41:~ ā<br>ubuntu@1p-172-31-39-41:~$dev.txtbuntu@ip-172-31-39-41:-$touch dev.txt1s<br>ubuntu@ip-172-31-39-41:~$ cat dev.txt<br>ubuntu@ip-172-31-39-41:-$ nano internship.txt<br>ubuntu@1p-172-31-39-41:~$<br>Mostly sunny30℃ Search ENGIN d0 12-12-202619:02<br>ERPX AVx (3) Wh Ask Gemini □ X ubuntu@ip-172-31-39-41:~ □<br>GNU nano 8.7.1 internship.txt<br>ello i am prudhvika<br>← C chatgpt.com/c/6b1d4578-e6a8-83.. Q ☆<br>AWS Spot Instance Report 由Claim offer<br>Practical execution:<br>Q<br>(/) Bash<br>O<br>In Nano:<br>Type your content.<br>Press Ctrl + 0 to save.<br>Press Enter to confirm the filename.<br>Press Ctr1 + X to exit.<br>Continue:<br>(/) Bash<br>cat > demo.txt<br>Welcome to AuS practical<br>+ Ask ChatGPT ①Think 0 WriteOut Read Tine Execute Location<br>Exit Read Replace Paste Justify ToLine<br>Mostly sunny30℃ Search ENGIN d0 12-12-202619:01<br><!-- End of picture text -->



<!-- Start of picture text -->
ubuntu@ip-172-31-39-41: ~ 0<br>buntu@ip-172-31-39-41:-$ cat > demo.txt<br>1come to aws ubuntu@ip-172-31-39-41:~$ cat demo.txt<br>1come to aws ubuntu@ip-1echo "Hello world" > hello.txtd"> hello.x<br>buntu@ip-172-31-39-41:~$ cat he11o.txt<br>ubuntu@ip-172-31-39-41:-$ touch text1 text2<br>ubuntu@ip-172-31-39-41:~$ 1s<br>demo.txt dev.txt hello.txtubun $:----cd internship.txt text1text2<br>ubuntu@ip-172-31-39-41:~$ nano myfirstfile.txt<br>Mostly sunny30℃ Search ENGIN d 12-12-202619:07<br>ubuntu@ip-172-31-39-41: 0<br>GNU nano 8.7.1<br>He1p Write out Where Is cut Execute Location Undo Set Mark To Bracket Previous<br>Exit Read File Replace Paste Justify Go To Line Redo Copy Where was Next<br>Mostly sunny30℃ Search ENGIN 12-12-202619:09<br><!-- End of picture text -->

### **Searching commands using grep** 

|**S.No. **|**Command**|**Explanation**|
|---|---|---|
|1|ls /bin|Lists executable files in the bin directory.|
|2|ls /bin \| grep echo|Searches for a filename containing echo.|



3 ls /bin \| grep ssh Searches for a filename containing ssh. 



<!-- Start of picture text -->
ubuntu@ip-172-31-39-41:~ X<br>ubuntu@ip-172-31-39-41:-$ 1s /bin<br>3cpio ngettext<br>VGAuthService nice<br>nisdomainname<br>aa-enab1ed n1<br>aa-features-abiaa-exec nohupnm<br>acpi_listenacpidbg nprocnroff<br>add-apt-repository nsenter<br>addr21ineaddpart ns1ookupnstat<br>apport-bug nsupdate<br>apport-cli ntfs-3g<br>apport-unpackappstreamc1iapport-collect ntfs-3g.probentfsclusterntfscat<br>aproposapt ntfsdecryptntfscmp<br>apt-add-repository ntfsfallocatentfsfix<br>ntfsinfo<br>ntfs1s<br>ntfsmove<br>ntfsrecover<br>ar ntfssecaudit<br>arch ntfstruncate<br>ntfsusermap<br>awkautomat-visualize3 ntfswipenumact1<br>b2sum numastat<br>base32 nue<br>base64bashbasenamebasenc objdumpobjcopypo<br>bashbugbc o eaeropenss1<br>b1kzonebitsboltct1 pageros-proberopenvt<br>bpftrace partx<br>bpftrace-aotrtbtrfs-convertbtrfs passwdpastepatch<br>btrfs-find-root pathchk<br>btrfs-image pcil<br>btrfs-map-1ogical pdb3<br>Mostly sunny30℃ Search ENGIN 12-12-202619:10<br>mkfifo xzcmp<br>mknod xzdiff<br>mksquashfs xzegrep<br>mktempmmc1i xzfgrepxzgrep<br>mokuti1 xz1ess<br>more xzmore<br>mount yes<br>mountpointmpstat ypdomainnamezcat<br>mt zcmp<br>mt-gnu zdiff<br>mtr zdump<br>mtr-packetmv zegrep<br>namei zfgrepzforce<br>nanonawkou zipdetailszgrepzless<br>nc.openbsd zmore<br>netaddrnetcatneqn psszzstdcatznew<br>netshaper zstdgrep<br>networkct1 zsstdess<br>networkd-dispatcher zstdmt<br>newgrp<br>ubuntu@ip-172-31-39-41:~$ 1s /bin | grep echo<br>echo<br>gnuecho<br>iessecho<br>ubuntu@ip-172-31-39-41:~$ 1s /bin | grep ssh<br>ssh<br>ssh-add<br>ssh-agent<br>ssh-argv0<br>ssh-copy-id<br>ssh-import-id<br>ssh-import-id-gh<br>ssh-import-id-1p<br>ssh-keygen<br>ssh-keyscan<br><!-- End of picture text -->

### **User management commands** 

|**S.No. **|**Command**|**Explanation**|
|---|---|---|
|1|sudo apt update|Updates the package list on Ubuntu/Debian.|
|2|sudo -i|Opens a root login shell.|





<!-- Start of picture text -->
3 whoami Displays the current username.<br>4 exit Exits the root shell or current session.<br>5 cat ~/.ssh/authorized_keys Displays authorized SSH public keys.<br>ubuntu@ip-172-31-39-41: ~<br>buntu@ip-172-31-39-41:~$ whoami<br>ubuntu<br>ubuntu@ip-172-31-39-41:~$ sudo<br>ro #----om1<br>root@ip-172-31-39-41:~# exit<br>logout<br>ubuntu@ip-172-31-39-41:~$ |<br><!-- End of picture text -->



<!-- Start of picture text -->
Mostly sunny30℃ Search ENGIN d 12-12-202619:16<br><!-- End of picture text -->

### **File permission commands** 

Linux uses permissions to control who can read, write and execute files. 

|**Permission **|**Meaning**|**Numeric value**|
|---|---|---|
|Read (r)|View file contents|4|
|Write (w)|Modify file contents|2|
|Execute (x)|Execute a file|1|



permission commands: 

|**Command**|**Explanation**|
|---|---|
|chmod u-x dev.txt|Removes execute permission from the owner.|
|chmod g+x dev.txt|Adds execute permission for the group.|





<!-- Start of picture text -->
chmod g+w dev.txt Adds write permission for the group.<br>chmod 755 dev.txt Owner gets full permissions; group and others get read and execute.<br>chmod 400 dev.txt Owner gets read permission only.<br>ls -l<br>Displays file permissions.<br>MINGW64:/c/Users/Naresh/Downloads<br>buntu@ip-172-31-39-41:-$ touchdev.txt<br>ubuntu@ip-172-31-39-41:~$ 1s -1<br>total 16<br>rw-rw-r---J-MJ-- nunqn nuunqnubuntu ubuntu 15 Dec 12 13:33nunqn nunqn0 Dec 12 13:48Dec 12 13:34 hello.txtdemo.txtdev.txt<br>-rw-rw-r-- 1z2 naunqn nunqnDec 12 13:32 internship.txt<br>-rw-rw-r-- 1-rw-rw-r--1nunqn nunqnubuntu ubuntu Dec 12 13:39 myfirstfile.txtDec 12 13:34text1<br>-rw-rw-r-- 1 ubuntu ubuntu Dec 12 13:34 text2<br>ubuntu@ip-172-31-39-41:~$chmod u-x dev.txt<br>ubuntu@ip-172-31-39-41:-$ 5:---2-innodubuntu@ip-172-31-39-41:~$buntuG1p-172-31-39-41:-$chmodchmod755 dev.txtg+w dev.txtg+x dev.txtu-x dev.txt<br>total 16ubuntu@1p-172-31-39-41:~$ 1s -1<br>-rw-rw-r-- 1 ubuntu ubuntu 15 Dec 12 13:33 demo.txt<br>-rw-r-xr-x 1bup :ts    s tt<br>-rw-rw-r-- 1<br>-rw-rw-r-- 1<br>-rw-rw-r-- 1-rw-rw-r-- 1 t t 2ct  22 n t ubuntu ubuntu 42 Dec 12 13:39 myfirstfile.txt<br>runn naunn I --J---nunqn nunqn0 Dec 12 13:34 text2<br>ubuntu@ip-172-31-39-41:~$ chmod 400 dev.txt<br>Lb-n 1 $:---2-n<br>total 16<br>ubuntu ubuntu 15 Dec 12 13:33 demo.txt<br>ubuntu ubuntu 0 Dec 12 13:48 dev.txt<br>nunqn nunqn Dec 12 13:34 hello.txt<br>rw-rw-r-- nunqn nunqn22 Dec 12 13:32 internship.txt<br>ubun 0 ui n---t-dt-rw-rw-r-- 1 ubuntu ubuntu-rw-rw-r-- nunqn nunqnnuunqn nuunqn42 Dec 12 13:39 myfirstfile.txt0 Dec 12 13:34 text20 Dec 12 13:34 text1<br>ubuntu@1p-172-31-39-41:~$ 1s -1total 16<br>-rw-rw-r-- 1 ubuntu ubuntu 15 Dec 12 13:33 demo.txt<br>-r------w- 1nunqn nunqn0 Dec 12 13:48 dev,txt<br>T -----rw-rw-r-- 1nunqn nunqn2 nuunqn nuunnDec 12 13:34 he11o.txtDec 12 13:32internship.txt<br>t   Dunn Dunn t ----- nuunn nunnnaunqn nuunqn Dec 12 13:39 myfirstfile.txtDec 1213:34 text113:34text2<br>ubuntu@ip-172-31-39-41:~$ exit<br>logout<br>Connection to 13.51.160.172 closed.<br>Mostly sunny30℃ Search ENGIN d 12-12-2026<br><!-- End of picture text -->



<!-- Start of picture text -->
ENGIN d 19:22<br>IN 12-12-2026<br><!-- End of picture text -->

### **Conclusion** 

Through this practical, I successfully learned the procedure for launching an Amazon EC2 Spot Instance using the AWS Management Console. I understood the process of selecting an Amazon Machine Image (AMI), choosing an instance type, creating a key pair, configuring network and storage settings, and enabling the Spot Instance option. 

I also learned how to connect to a remote Linux instance using Git Bash and SSH. By executing various Linux commands, I gained practical knowledge of directory navigation, file creation, file management, searching, user management, and file permissions using commands such as pwd, ls, cd, touch, cat, grep, and chmod. 

Overall, this experiment helped me understand the practical applications of AWS cloud computing, EC2 instance management, Linux command-line operations, and secure remote server access. It improved my knowledge of cloud infrastructure and Linux system administration. 

