Scenario - trying to connect to EC2 using ./ec2-setup-scylla.sh script
Result - authentication failed error message prompt
Debug steps - Verify with other credentials that the problem persist, verify on other machine that the original credentials are correct (by connect to AWS with them).
Solution - The computer clock NTP was not setup correctly, sync the clock solved the problem.
