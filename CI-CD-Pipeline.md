# Setting up the CI/CD Pipeline using Github Actions on GraphSpace

## Background 

Currently the Graphspace code repository has a lot of mismatched dependency issues & consist no automating techniques in their repository to release or test graphspace image while deploying to production. The Project aims to stabilise & setup the CI/CD pipeline for Graphspace project. The project involves creating a Production ready Dokcerfile setup to install graphspace locally. The project also focuses on automating the release workflow of Docker image to Docker-registry services like AWS ECR or Dockerhub, automating the releasing, testing PR , labelling (PR's & Issues), performing necessary security checks & image vulnerability scans by creating multiple workflows with Github Actions

## Goal

This project aims to stabilize the project and its code repository as there are multiple dependencies so, this will also help in reducing problems and blockers while setting up this project locally and also setting up the pipeline and checks for the PR to be merged into the master.

1. **Graphspace dependency issues**

Resolve blockers and issues while setting up GraphSpace locally and running this project for eg. upgrading versions of some libraries, resolving requirements.txt file by adding all remaining libraries, installation issues, etc.

2. **Create a Dockerfile** 

Creating a docker file for this project which provides a suitable environment for running this project with all required dependencies. Create a docker-compose file that helps us to run this project in Github action workflows and create this image and also helps us to run this locally with minimal setup.

3. **Setup GitHub Actions**

Set up the workflow for the GitHub actions which will provide a suitable environment for running this project and no PR can be merged without the jobs and checks being successful in the workflow. On every pull request and for every commit in the PR, the GitHub actions should trigger all the workflows and jobs written for this project.

## Overview of Work Done

### Community Bonding (May 5, 2023 - May 28, 2023)

- Understood the Graphspace codebase.
- Discussed detailed workflow with mentors along with implementation ideas.
- Refined the strategic plan for project completion.

### Phase One (May 29, 2023 - June 30, 2023)

- Major Bug fixes done: [(efa207)](https://github.com/Murali-group/GraphSpace/pull/465/commits/efa207d588dea968e214f27bbabf8f0a350db756)
  - Fixed file extension typo for base.html inside templates folder for bootstrap-table static component
  - Bumped psycopg2 version from 2.6.2 to 2.7.4, added lxml inside requirements.txt
  - Removed bootstrap and bootstrap-table from bower.json to install.sh for smooth installation of Graphspace
- Created a locally deployable Docker-Compose file with Dockerfile [(efee21f)](https://github.com/Murali-group/GraphSpace/pull/465/commits/efee21fe712fcaa4a9c80f407da656ecea53b97b) [(Demo)](https://user-images.githubusercontent.com/60398112/250123361-53af69d1-226b-4aa1-a523-a8be1a5c1c59.gif)
  - Added elasticsearch and postgres support for docker-compose
- Created a image deploy workflow to ECR using Github Actions [(d292024)](https://github.com/Murali-group/GraphSpace/pull/465/commits/d29202467559c5dac951ef1b52514019ad2919fe) [(Demo)](https://user-images.githubusercontent.com/60398112/260765913-d3cc1910-ab83-46eb-850e-8d636dde0fa8.mp4)


### Phase Two (July 1, 2023 - July 31, 2023)
- Added some extra github actions workflow for quality & labeling [(f8ce6e9)](https://github.com/Murali-group/GraphSpace/pull/465/commits/f8ce6e9b562ab5577f98ae94e07cde1234312796)
   - branch label to a PR [(Demo)](https://user-images.githubusercontent.com/60398112/258657229-76702e1f-3810-4d95-b6a9-922ca92d255a.gif)
   - Label an issue name to a opened issue [(Demo)](https://user-images.githubusercontent.com/60398112/260765938-630189f3-a413-4a1d-8317-b9a9c187bf57.mp4)
   - assign people to a PR [(Demo)](https://user-images.githubusercontent.com/60398112/258657260-ffff64bf-c0fe-4e67-86b0-7bdcf440d6ad.gif)
- Fixed issue installing graphspace on mac [(acf602b)](https://github.com/Murali-group/GraphSpace/pull/465/commits/acf602bfb5635936b86c5cf696e97945f6afabca) 
- Added documentation for installing graphspace locally on wiki page on graphspace repository [(link)](https://github.com/Murali-group/GraphSpace/wiki/Running-Graphspace-using-Docker-&-Docker%E2%80%90Compose)
- Added a Dockerhub workflow to push Graphspace image to dockerhub [(c815599)](https://github.com/Murali-group/GraphSpace/pull/465/commits/c8155996effe8746fb5e1d6309cc99a278eaa3ae) [(Demo)](https://user-images.githubusercontent.com/60398112/260765858-c3ce3df2-2215-4344-8e11-69ddd6fe3b71.mp4)


### Phase Three (August 1, 2023 - August 28, 2023)
- Added Trivy Vulnerability Scannner to scan docker Images [(Demo)](https://user-images.githubusercontent.com/60398112/258657284-fd45d065-4dc0-42aa-92fd-015c2550b6c3.gif)
- Created Project Report (Work Product) on github using a Gist File. [(Gist File)](https://gist.github.com/maheshkasabe/0218efdc41da263331a99588573adec7)
   -  Added Documented work report 
   -  Added gif/Video assets in the report
- Completed the buffer task of the previous weeks

## Skills

List skills/technologies that the student should be familiar with.

Python, Django, Docker, YAML, GithubActions(essential)
AWS (nice to have)
