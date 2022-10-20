### Steps to Set Up Access to the Harvard Cluster
_Last Updated 6 April 2021 RC_
***


Please click the links in the list as they have step by step instructions :) 

<p>&nbsp;</p>

**1. Set up:**

To set up Harvard access and SSH login, please follow these steps:

 * Open the [Cluster Quick Start Guide](https://docs.rc.fas.harvard.edu/kb/quickstart-guide/#2_Set_a_password_and_setup_OpenAuth_for_two-factor_authentication)

     * Will set up the two-factor authorization required for access. 

 * [File transfer](https://docs.rc.fas.harvard.edu/kb/sftp-file-transfer/), will need to download [filezilla](https://filezilla-project.org/download.php?type=client) 

<p>&nbsp;</p>

**2. SSH login to the terminal**

1. `ssh your_username@login.rc.fas.harvard.edu`

2. First password = the password you set up

3. Second password = Authentication code = the changing numbers   

<p>&nbsp;</p>

**3. Set up GitHub**

Connecting GitHub to the Cluster

i. Generate an SSH key:   `ssh-keygen -t ed25519 -C "your_github_email_address_here"`

_(Don't enter a passphrase so just keep pressing enter)_   

<p>&nbsp;</p>

ii. Now you have to copy that public key that you just generated and add it to your GitHub account

- `vi ~/.ssh/id_ed25519.pub`

- Press `i`, then copy the full text inside this file

- Press `esc` and then type `:q` 

<p>&nbsp;</p>

***Move to the internet***
* Go to GitHub
* Top righthand corner click on your profile
* Go down to and click "Settings", 
* Lefthand side of the page, click "SSH and GPG Keys"
* Click "New SSH Key"
* Paste the SSH Key that was copied
* Give it a name, something like "Harvardhpc"
* Save

<p>&nbsp;</p>

***Back on the terminal*** 

Type `ssh -T git@github.com`

This is all fine if you get something like this as output:
`The authenticity of host 'github.com (140.82.114.3)' can't be established.
RSA key fingerprint is SHA256:asdfasdfasdghfghredfhsuaio;lkjb guidiojslfsd.
RSA key fingerprint is MD5:1asdfluiopvi;lkhuoikhiuopekadfxcdrwaeg.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'github.com,140.82.114.3' (RSA) to the list of known hosts.
Hi rebeccaclarklshtm! You've successfully authenticated, but GitHub does not provide shell access.`

Type `git --version` to check if you have git installed.

`git config --global user.name "your_github_username"`

`git config --global user.email "your_github_email_address@example.com"`

Check it's configured:   `git config --global --list`

<p>&nbsp;</p>

### Clone the tbvax repository 

We're going to **clone via SSH**

i. Clone the repository `git clone git@github.com:lshtm-tbmg/tbvax.git`

ii. Initialize the folder: `cd tbvax`

ii. Switch to _your_ branch:  `git checkout yourbranchname`

<p>&nbsp;</p>

### Need to load the R module and run the renv to ensure the packages are installed

Ensure you're in the tbvax folder:    `cd tbvax`

i. Load the R version:  `module load R`

ii. Load R:  `R`


This should start running the `renv` to check that everything is installed, follow the instructions.



***
## Additional Notes


### 1. SSH login

1. `ssh your_username@login.rc.fas.harvard.edu`

2. First password = the password you set up

3. Second password = Authentication code = the changing numbers 

<p>&nbsp;</p>

### 2. Some helpful git commands 

i. Check if there are new changes to the branch: `git status`

ii. Pull new changes in: `git pull`

iii. Commit and push changes: `git commit -m "your message here"` then `git push`

<p>&nbsp;</p>

If VPN needed:
* Discusses the VPN (see below for further details) 
[VPN](https://docs.rc.fas.harvard.edu/kb/vpn-setup/), will need to download Cisco AnyConnect Client

***

### Steps for Running Emulation on the Harvard Cluster

#### Updated 12.02.2021 RC

***

### Set-up

Open:
1. Filezilla

2. The terminal, and sign in using SSH login:
     - `ssh your_username@login.rc.fas.harvard.edu`
     - First password = the password you set up
     - Second password = Authentication code = the changing numbers 

Once on the terminal, do this FIRST every time to make sure you're up to date:
1. `cd tbvax`
2. `git pull`

***

### Running Emulation

The scripts that I use are in tbvax in the RC branch in `cluster_scripts/harvard` called `run_em1w.sh` and `run_em10w.sh`. They run one and ten waves for *multiple countries* respectively.


Now with the script on your home directory:
- Change jobname, file/filepath of countries to run (if necessary), and number of emulation waves (-n option) if needed
- **NOTE** the script is annotated to explain _where_ the changes need to be made and what the different options mean

<p>&nbsp;</p>

Submit the job by using:

`sbatch --array=1-# run_em1w.sh`

**NOTE** replace '#' in the above with the number of countries to run (corresponding to the number of rows in the countries to run file)

<p>&nbsp;</p>

Check submitted jobs: 

`squeue -u your_harvard_username --sort=+i`

`sacct -u your_harvard_username`

<p>&nbsp;</p>

Cancel jobs that are currently running: 

`scancel jobid` 

<p>&nbsp;</p>

SLURM Resources: [Convenient Commands](https://docs.rc.fas.harvard.edu/kb/convenient-slurm-commands/)
