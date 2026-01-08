## Week 01 - Docker and GitHub Setup

### GitHub Setup: 
Action: Created an issue in the StudentWiki repo to be added to the bcb420-2026 organization.

Repository URL: https://github.com/bcb420-2026/Neyo_Thakkar

### Docker Setup: 

I used the Docker Desktop GUI for my windows setup. These are the settings I used:

Image used: risserlin/bcb420-base-image:winter2026

Image ID: sha256:0726c7a22a0da80d557a2a22e085a69968f8921c6e9dbf14ef9cc955be851fd5

Container Name: BCB420

Parameters Settings:

Port Mapping: Host 8787 -> Container 8787

Environment Variables: PASSWORD = [nope]

Volume Mapping (Host Path): C:\Users\neyo0\OneDrive\Desktop\BCB420

Volume Mapping (Container Path): /home/rstudio/projects

Then accessed the RStudio Server interface by googling http://localhost:8787 using the default username rstudio and my changed password.

### Errors:
I didn't exactly know what to put in for the parameters and settings. I already have a container now so don't think I will need to use them again, but never know I guess. 