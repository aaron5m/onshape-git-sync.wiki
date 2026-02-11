## Installation & Usage

Follow these steps to set up and run the Onshape snapshot automation:

0. **You will need**
  - [Docker](https://www.docker.com/get-started/) 
  - an onshape document id (the **alphanumeric** string, no slashes, in the url after document/ when you open your document)
  - an onshape API key and Secret key [Onshape API Keys](https://onshape-public.github.io/docs/auth/apikeys/)
  - a github classic personal access token [Github Classic Personal Access Token](https://medium.com/@mbohlip/how-to-generate-a-classic-personal-access-token-in-github-04985b5432c7) 

1. **Fork the repository in Github**   
then go to your own repo and continue https://github.com/your-username/onshape-git-sync

2. **Clone YOUR repository to your Local Machine or EC2**
```   
git clone https://github.com/your-username/onshape-git-sync.git
cd onshape-git-sync
```

3. **Hide your environment variables from git**    
Rename your onsync.env.sample file to onsync.env
```
cp onsync.env.sample onsync.env
rm onsync.env.sample
```

4. **Set your environment variables**  
Edit your onsync.env file to include your secret information (not tracked by git)
```
ONSHAPE_DOC_ID=yourOnshapeDocId
ONSHAPE_API_KEY=yourAPIkey
ONSHAPE_SECRET_KEY=yourSecretKey
GITHUB_TOKEN=yourGithubToken
```

5. **Run the setup script**  
Execute the main shell script to build the Docker container, run it for the first time, and schedule hourly updates via cron:
```
bash start_onsync.sh
```

6. **See your utomated snapshots**  
  - The script will monitor your Onshape project for new official versions every hour.  
  - Each version is saved in the `snapshots` folder with metadata, elements, and images.  
  - Any changes are automatically pushed to your GitHub repository.
    - You, or anyone, can see them at https://github.com/your-username/onshape-git-sync/tree/main/snapshots
    - You can write an introduction above the first line in snapshots/README.md and the updater will leave your introduction alone.

<img width="1357" height="867" alt="Screenshot 2026-02-11 at 18 02 50" src="https://github.com/user-attachments/assets/d436abf1-b828-4e73-bfec-f106ee1ab0f6" />

