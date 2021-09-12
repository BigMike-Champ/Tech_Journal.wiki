These are the configuration steps that were taken for Web01 on the LAN network:


## Networking:
1. ens192 is 10.0.5.100 on the LAN network

## Google Authenticator Installation
### Install the Authenticator on Web01
`sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`

`sudo yum install google-authenticator`

### To set up the authenticator

`google-authenticator`

A series of questions will be prompted for you to answer, the answeres I put in were:

`Do you want authentication tokens to be time-based (y/n) yes`

`Do you want me to update your "/home/<user>/.google_authenticator" file (y/n) yes`

`Do you want to disallow multiple uses of the same authentication token? This restricts you to one login about every 30s, but it increases your chances to notice or even prevent man-in-the-middle attacks (y/n) yes`

`By default, tokens are good for 30 seconds. In order to compensate for possible time-skew between the client and the server, we allow an extra token before and after the current time. If you experience problems with poor time synchronization, you can increase the window from its default size of +-1min (window size of 3) to about +-4min (window size of 17 acceptable tokens). Do you want to do so? (y/n) no`

`If the computer that you are logging into isn't hardened against brute-force login attempts, you can enable rate-limiting for the authentication module. By default, this limits attackers to no more than 3 login attempts every 30s. Do you want to enable rate-limiting (y/n) yes`

## SSH Configuration

1. Open and edit the /etc/pam.d/sshd file

`sudo vim /etc/pam.d/sshd`

2. In the file type at the bottom the following line:

`auth required pam_google_authenticator.so nullok`

3. Open the /etc/sshd/sshd_config file

`sudo vim /etc/sshs/sshd_config`

4. Uncomment the following:

`ChallengeResponseAuthentication yes`

5. Comment the following

`ChallengeResponseAuthentication no`

6. Restart ssh

`sudo systemctl restart sshd.service`