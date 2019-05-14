### Prep
1. After requesting access, you should receive:
    * Emails with your NETHZ username and password. You can manage your NETHZ account [here](https://iam.password.ethz.ch/ethzWebcenter/changeMyEthPassword.do).
    * A letter with a QR code (comes by post).
1. Install the FreeOTP app on your phone, and scan the QR code with it.
1. If you haven’t already, add the ssh key you created for Leonhard Med to your ssh profile:
    `ssh-add ~/.ssh/id_rsa_for_leomed`
1.  Create and configure your `.ssh/config` with the following:
```
Host medinfmk login.medinfmk.leonhard.ethz.ch
    User your_eth_username_here
    HostName login.medinfmk.leonhard.ethz.ch
    ProxyCommand ssh -Y %r@jump.leomed.ethz.ch -W %h:%p
```

### Connect to Leonhard Med
1. `ssh medinfmk`
2. This will first prompt you for a verification code. Get this from the FreeOTP app.
3. Then enter your NETHZ password.

NOTE that access to LeoMed is IP-restricted, so it will only work when you are in the office (or on the ETH network I guess?).

Our project space for storing data is `/cluster/dataset/medinfmk`.

If you run into any problems, you can open a ticket by sending an email to cluster-support@id.ethz.ch.