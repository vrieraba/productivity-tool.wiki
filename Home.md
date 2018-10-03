![Producticity Tool logo](https://github.com/vrieraba/productivity-tool/blob/master/logo.PNG)

# Welcome to the Productivity Tool Wiki!

**New to Productivity Tool and just want to get started? See the [installation](https://github.com/vrieraba/productivity-tool/wiki/Installing-Productivity-Tool) section.**

## Introduction

## Useful docker commands
- Clean <none> images:
```
docker rmi $(docker images -qa -f 'dangling=true')
```
- Access container terminal
```
docker exec -it container_id /bin/sh
```
- Generate docker repository version
```

```

## Release procedure
1. Tag your image in docker
```
docker tag image_id victor85/productivity-tool:release_number
```

2. Push repository to Docker hub
```
docker push victor85/productivity-tool
```

3. Create new release tag in GitHub

## Releases
Releases can be found here: https://github.com/vrieraba/productivity-tool/releases. Also check the Upgrading List to the Right for Release Notes and other Details on the various Versions.