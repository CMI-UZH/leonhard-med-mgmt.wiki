1. After requesting access, you should receive:
    * Emails with your NETHZ username and password. You can manage your NETHZ account [here](https://iam.password.ethz.ch/ethzWebcenter/changeMyEthPassword.do).
    * A letter with a QR code (comes by post).
1. Install the FreeOTP app on your phone, and scan the QR code with it.
1. If you haven’t already, add the ssh key you created for Leonhard Med to your ssh profile:
    `ssh-add ~/.ssh/id_rsa_for_leomed`
1. Connect to Leonhard Med:
    * `ssh -J <MY_NETHZ_USERNAME>@jump.leomed.ethz.ch:22 <MY_NETHZ_USERNAME>@login.medinfmk.leonhard.ethz.ch`
    * This will first prompt you for a verification code. Get this from the FreeOTP app.
    * Then enter your NETHZ password.
NOTE that access to LeoMed is IP-restricted, so it will only work when you are in the office (or on the ETH network I guess?).

Our project space is `/cluster/dataset/medinfmk'.

If you run into any problems, you can open a ticket by sending an email to cluster-support@id.ethz.ch.