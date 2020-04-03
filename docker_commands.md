Jenkins pipeline with sonar integration :

1. Download jenkins and follow install instuctions
2. Download sonar and follow install instructions
3. Create pipeline based project
4. 


docker container start jenkins_siri_dad
docker container start sonarqube_siri_dad1


Rename running docker container
docker rename old_container_name new_container_name


How to test sonar sack Local Curl:

curl -X POST --data-urlencode "payload={\"channel\": \"#build-team\", \"username\": \"webhookbot\", \"text\": \"This is posted to #build-team and comes from a bot named webhookbot.\", }" https://hooks.slack.com/services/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

Docker Sonar :
docker run -d -p 9000:9000 -p 9092:9092 sonarqube:7.9.2-community --name <image_name>

token:
ccf4db633c6a5c3a8d8572e5717acbbf40bcd9e4

Validate Jenkins Pipeline File settings:
There is Visual Studio Plugin for validating jenkins file. Below link will help you to understand how this plugin works
https://jenkins.io/blog/2018/11/07/Validate-Jenkinsfile/



How to create network between two containers :
https://www.digitalocean.com/community/questions/how-to-ping-docker-container-from-another-container-by-name

