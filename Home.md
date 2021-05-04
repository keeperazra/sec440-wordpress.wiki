Welcome to the sec440-wordpress wiki!

Joe: `1qaz@WSX3edc`  
Deployer: `unsecurepassword`

These should not be used in any environment!

### Running ansible
1. First run `ssh localhost` to add localhost to the known hosts file.
2. cd into the `/home/joe/ansible` directory
3. Run `ansible-playbook -u deployer -k -i inventory.txt play.yml`
    * Enter Deployer's password, as seen above