## Week 01 - Docker, GitHub, and Homework 01

### GitHub Setup: 
---
Created an issue in the StudentWiki repo to be added to the bcb420-2026 organization.

Repository URL: https://github.com/bcb420-2026/Neyo_Thakkar

### Docker Setup: 
---
I used the Docker Desktop GUI for my windows setup. These are the settings I used:

<details>
<summary><b>Click to view Setup Parameters</b></summary>
Image used: risserlin/bcb420-base-image:winter2026

Image ID: sha256:0726c7a22a0da80d557a2a22e085a69968f8921c6e9dbf14ef9cc955be851fd5

Container Name: BCB420

Parameters Settings:

Port Mapping: Host 8787 -> Container 8787

Environment Variables: PASSWORD = [nope]

Volume Mapping (Host Path): C:\Users\neyo0\OneDrive\Desktop\BCB420

Volume Mapping (Container Path): /home/rstudio/projects

</details>

Then accessed the RStudio Server interface by googling http://localhost:8787 using the default username rstudio and my changed password.

### Homework 01
---
Created a Dockerfile using bcb420-base-image:winter2026 as the base and added DESeq2, pheatmap, and enrichplot.

Built the image using: "docker build -t bcb420-neyo-image" in command line.

Created a container named BCB420_Updated using the new image (used the same parameters as above)

Created a rmd file containing code that outputs the requested 5x10 matrix, with the names of the rows and columns changed, and fold change calculated. 

### Errors:
---
1) I didn't exactly know what to put in for the parameters and settings. I already have a container now so don't think I will need to use them again, but never know I guess. 

2) ERROR: error during connect: Head "http://%2F%2F.%2Fpipe%2FdockerDesktopLinuxEngine/_ping": open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified.

- Fix: Realized Docker Desktop wasn't running. Just launched it and it worked.

3) Failed to run image. (HTTP code 400) bad parameter - Invalid container name (BCB420 - UPDATED), only [a-zA-Z0-9][a-zA-Z0-9_.-] are allowed.

- Fix: Tried to use parentheses in the name instead of spaces. Renamed it to BCB420_Updated without special characters.
