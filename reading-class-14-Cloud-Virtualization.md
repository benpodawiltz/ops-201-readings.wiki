# Importance of Virtualization in the Amazon EC2 Cloud
> A good use case to illustrate the importance of Cloud virtualization in IaaS cloud service model

## What is Virtualization?
1. Began in 1960's: made popular by VMWare in 1999 when it introduced cheap Intel hardware allowing anyone to virtualize a computer with resources
2. Same model extended to cover network, storage, data devices, and aopplications

## Vitualization and the Amazon IaaS Cloud Service Model
1. Amazon Elastic Compute Cloud (EC2) ~ an IaaS serice that provides virtual servers based on Xen hypervisor
2. Hypervisor acts as the virtual machine manager that sits on top the host system where all the customer services run
3. “The relationship of the hypervisor to the host operating system and to the virtual machine is one of the key distinguishing characteristics of the different virtualization systems.” (Amies, Sluiman, and Tong, 2017)
4. Amazon Machine Image (AMI), a virtual appliance, responsible for creating on-demand virtual machines within EC2
5. EC2 instances use the storage through Ephemeral (temporary) or Elastic Block storage snapshots store in Amazon S3
6. CloudWatch monitors AWS cloud resources and how traffic is load balanced

## Conclusion
1. EC2 would not exist without the virtualization which is at the core of IaaS model and EC2 implementation
2. Virtualization allows different types of machines on various sizes on top hardware
3. Huge bonus/Advantage is ability to control  virtualization through a web interface and manage the entire system through the API
4. Examples of Similar IaaS: Compute Engine from Google, Microsoft Azure, Eucalyptus or OpenStack

[Source: https://www.joe0.com/2017/06/11/importance-of-virtualization-in-the-amazon-ec2-cloud/]

NYT Article ~ "What Google Learned From Its Quest to Build the Perfect Team"

__Synopsis__

After Google attempted to create the Ultimate Team, crafting and implementing surveys to collect data, no social norms emerged from the data. The "who" in the team was not as relevant as to the chemistry within the group. A team that had inadvertently or specifically created space for "psychological safety" was more prone to have effective outcomes because team members were more comfortable taking personal risks in connection with their team mates. "Conversational turn-taking and empathy" were noted in the article as important attributes within a team that had stronger social bonds. Otherwise known as Emotional Intellegince which the article does not mention. Picking up on cues from co-workers, sharing space in meetings so all voices are heard, and creating a space where people can share baring judgement from thier peers all seem to formulate a team that on the outside may not meet idealistic conventions of the "best team" but performed better overall. People making real connections in the community in which they work are more likely to be trusting of thier teammates, be more comfortable taking risks, and be engaged in the group dynamic.

[Source: https://www.nytimes.com/2016/02/28/magazine/what-google-learned-from-its-quest-to-build-the-perfect-team.html]