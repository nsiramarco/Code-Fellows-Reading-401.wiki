## Capital One Data Breach

1. What were the three commands used for the attack?
     * Obtain Credentials: The initial command helps you get security credentials called ****-WAF-Role account (an IAM account) to gain higher access to AWS Web Application Firewall (WAF).
     * List Buckets: Next, by using the obtained security credentials from the ****-WAF-Role account, you can execute the second command to view the files and folders (S3 buckets).
     * Download Files - Lastly, the third command utilizes the ****-WAF-Role account to download files accessible by those credentials.

2. What misconfiguration of AWS components allowed the attacker to access sensitive data?
     * The Financial Institution's public announcement stated that the attack was a result of misconfiguration in their firewall and broader-than-intended permissions. The attackers used this opportunity to gain access to resources, potentially through an SSRF attack.


3. What are two of the AWS Governance practices that could have prevented such attack?
     * In any production environment, avoid granting EC2 instances IAM roles that enable attaching or replacing role policies.
     * Regularly remove unused cloud resources, particularly EC2 instances and S3 buckets, that remain from previous development or production debugging activities.



References

[Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)