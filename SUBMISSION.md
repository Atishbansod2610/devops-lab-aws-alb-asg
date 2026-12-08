# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Terminate one server on purpose and paste the Auto Scaling activity history and a loop of `curl` against the load balancer during the replacement. Did any request fail? What decides how many?

**Your answer:**

I have terminated one instance (i-0a1f7db5fae822b93). 
During the termination and replacement process, I observed some failed requests:

HTTP 502 (Bad Gateway)
HTTP 000 (connection failure)
HTTP 200 (successful requests)
Curl output:- 200 200 200 200 200 09:50:47
200 200 200 200 200 09:50:49
200 200 200 200 200 09:50:51
200 200 200 200 200 09:50:54
200 200 200 200 200 09:50:56
200 200 200 200 200 09:50:58
200 200 200 200 200 09:51:00

### Q2. Show the security groups: why does the instance group allow port 80 from the load balancer's group and not from the world?

**Your answer:**

the ALB allows the HTTP traffic on port 80 as its the internet facing. As the users can access the application from the public LB. the LB can forward request from the ec2 but the external people cannot ACCESS the ec2.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

atish@Administrator:~/devops-lab-aws-alb-asg$ ./verify.sh
Your handle: atish (the checks look only at ...-atish)
PASS  no AWS keys in the repository
== The load balancer ==
PASS  an Application Load Balancer named clippy-alb-<handle> exists, internet-facing and active
PASS  it spans at least 2 availability zones
PASS  target group clippy-web-<handle>: HTTP port 80, health check on /healthz
PASS  health check is fast: interval 30s or less, unhealthy threshold 3 or less
PASS  a listener on port 80 forwards to the target group
== The Auto Scaling group ==
PASS  an Auto Scaling group clippy-web-<handle> exists
PASS  minimum 2, maximum 4 (and desired between them)
PASS  health check type is ELB (a server that fails /healthz is replaced, not just one that is powered off)
PASS  it is attached to the target group
PASS  its servers are spread over at least 2 availability zones
PASS  a target tracking policy on average CPU (target between 30 and 70)
PASS  servers are tagged lab=aws-alb-asg and student=<handle>, and require IMDSv2
== The security groups ==
PASS  the load balancer accepts port 80 from anywhere and nothing else
PASS  the servers accept port 80 ONLY from the load balancer's security group (not from the internet, not by CIDR)
== Use it ==
PASS  at least 2 targets are healthy
PASS  20 requests to the load balancer all answer 200
PASS  the answers come from at least 2 different servers (the version field shows the instance id)
PASS  the activity history shows a server terminated and a replacement launched (you killed one on purpose)

ALL CHECKS PASSED (19/19)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

atish@Administrator:~/devops-lab-aws-alb-asg$ ./verify-teardown.sh
Checking account 686699774218, region us-east-1, handle atish
PASS  no Auto Scaling group clippy-web-atish
PASS  no load balancer clippy-alb-atish (it bills every hour)
PASS  no target group clippy-web-atish
PASS  no launch template clippy-web-atish
PASS  no running server tagged lab=aws-alb-asg for you
PASS  no security groups clippy-alb-atish or clippy-web-atish

TEARDOWN VERIFIED (6/6) in account 686699774218
