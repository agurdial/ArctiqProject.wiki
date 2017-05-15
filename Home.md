# ## # Arctiq Quest For Success

Deploying an AWS Instance using Ansible

1. Create a free AWS account (https://aws.amazon.com/console/), click sign-in to console at the top left of the page
2. On you linux machine Generate SSH Keys (this will be used to authenticate to AWS) - ssh-keygen 
3. On you linux machine install ansible - sudo apt-get install ansible
4. create a directory on your desktop - mkdir <foldername>
5. Go into that directory - cd <foldername> 
6. In that folder create your inventory file and call it hosts - touch hosts
7. For this portion of the assignment create a host pointing to your local host 
   example:   [localhost] 
              localhost ansible_connection=local

8. Later on in the lab we will add [Webserver] to deploy an web application using ansible
9. Using the command line use ansible to ping your local host - ansible -i host -m ping localhost (if successfull you should revice a pong in return)
10.
