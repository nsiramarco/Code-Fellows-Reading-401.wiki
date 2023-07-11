## AWS Architecture

1. Explain the levels of abstraction in AWS to someone without a technical background.

     * The lowest level is the physical servers, which are the actual machines that run your code. This allows you to have complete control over the hardware, but you will also have to manage all of the details, such as provisioning and configuring the servers.

     * The next level is virtual machines (VMs) and they are software-based emulations of physical servers. It is more isolated environment for your code and they are easier to manage than physical servers. However, you still have to manage some of the underlying hardware, such as the hypervisor that runs the VMs.

     * The highest level is serverless computing services, such as AWS Lambda, allow you to run code without having to worry about the underlying hardware. You simply write your code and deploy it to the service, and the service will take care of the rest. This is the most hands-off approach to compute, but it also gives you the least control.


2. What are the control plane and data plane responsible for in container abstraction?

     * The control plane is responsible for managing the containers and includes tasks such as scheduling containers, managing their lifecycle, and providing networking and storage for them. 

     * The data plane is responsible for running the containers and includes tasks such as providing CPU and memory resources for the containers, and handling network traffic

3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?

     * AWS Lambda falls into the function abstraction layer. This means that you can run single functions on Lambda without having to worry about the underlying infrastructure. Lambda is a serverless computing service, which means that AWS takes care of managing the underlying infrastructure. This makes it a very easy and cost-effective way to run small, event-driven applications.

     * What makes Lambda special is that it is a very event-driven service which means that you can trigger Lambda functions in response to events, such as an HTTP request or a file upload. This makes it a very flexible service that can be used for a variety of purposes.


#### References

[AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)

[13 Compliance Frameworks for Cloud-based Orgs](https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations)

[Cloud Security Alliance (CSA)](https://cloudsecurityalliance.org/)

[Cloud Controls Matrix (CCM)](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)

[CSA Security Guidance for Cloud Computing](https://cloudsecurityalliance.org/research/guidance/)t so special?