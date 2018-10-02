## How to install Productivity Tool on your computer:

Productivity Tool is built in docker, so it can be easily installed in any computer (MacOs/Windows/Linux) in just 2 steps.  
1. Download docker repository from Docker Hub
```
docker pull victor85/productivity-tool
```
2. Run docker image
```
docker run -v c:/Users/your_user/ProductivityToolData:/mnt/ProductivityToolData -p 8080:8080 -t victor85/productivity-tool
```