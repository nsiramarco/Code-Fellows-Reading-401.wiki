## Amazon GuardDuty

1. What are some of the IoCs that GuardDuty can detect?
     * Compromised instances: such as malware serving or unauthorized bitcoin mining. 
     * Identifies communication with known malicious IP addresses and domains, 
     * Unusual login patterns and the use of exposed credentials.

2. What are some of the data sources which GuardDuty can use?
     * GuardDuty analyzes data from sources like CloudTrail events, VPC flow logs, DNS logs, S3 logs, and more. 
     * It also considers features like Kubernetes audit logs and RDS login activity to detect potential security issues.

3. How does GuardDuty use access behavior to spot potential malicious activity?
     * GuardDuty monitors AWS account access behavior to spot unusual activities by using threat intelligence feeds with machine learning algorithms to identify unexpected behavior, such as unauthorized infrastructure deployments or unusual API calls that might indicate a security threat.



References

[What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)


[AWS re:Inforce 2019: Threat Detection on AWS: An Introduction to Amazon GuardDuty (FND216)](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)