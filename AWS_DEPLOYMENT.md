# Week 7 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `calculator-webservice` (`target/calculator-webservice-1.0.0.jar`) to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Sandesh Basnet
- **Student ID:** 77576075
- **AWS Region:** Asia Pacific (Sydney), `ap-southeast-2`
- **Elastic Beanstalk URL:** <http://ccd-week7-java-calculator-env.eba-dksb2kha.ap-southeast-2.elasticbeanstalk.com/>
- **Info Endpoint Tested (`/api/info`):** <http://ccd-week7-java-calculator-env.eba-dksb2kha.ap-southeast-2.elasticbeanstalk.com/api/info> returned HTTP 200 and identified `calculator-webservice`.
- **Cleanup Confirmed (EB Environment Terminated):** Yes. The AWS CLI reported `ccd-week7-java-calculator-env` as `Terminated`. I verified that the Elastic Beanstalk application and its uploaded JAR were gone, then removed the temporary EC2 role and instance profile used for this lab.

## Reflection & Observations
1. `server.port=${PORT:5000}` lets the environment choose the application port using `PORT`. The default is `5000`, which matches the Elastic Beanstalk Java proxy configuration and also works for local testing.
2. I ran `CalculatorClient` against the live URL with inputs `20` and `4`. Addition returned `24`, subtraction `16`, multiplication `80`, and division `5`. Each operation returned HTTP 200. A separate divide-by-zero request returned HTTP 400 and the JSON message `Cannot divide by zero`.
3. The Week 6 SOAP service uses XML envelopes and exposes a WSDL contract, which WCF tooling can use to generate a typed client. The Week 7 calculator returns compact JSON from ordinary HTTP GET requests, so the Java client can call it with `HttpClient` and a tool such as Postman can test it directly.
4. The system Java was Java 8, so I used Corretto 21 with Maven to create the executable JAR. I uploaded the JAR and launched a single `t3.micro` instance using the AWS CLI. Elastic Beanstalk reached `Ready` with health `Ok`, and both `/` and `/api/info` returned HTTP 200.
5. Terminating the environment stops the EC2 instance and releases its associated resources. That stops the environment from consuming further instance hours and helps preserve any applicable AWS credits.
