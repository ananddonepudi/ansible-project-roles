ansible-galaxy collection init ananddonepudi.pulsewebapps
ansible-galaxy collection build pulsewebapps
ansible-galaxy collection publish demo-pulsewebapps-1.0.0.tar.gz

echo "ae66axxxx" > /home/ec2-user/.ansible/galaxy_token
chmod 600 /home/ec2-user/.ansible/galaxy_token

ansible-galaxy collection publish /home/ec2-user/demo/ananddonepudi-pulsewebapps-1.0.0.tar.gz
ansible-galaxy collection publish ananddonepudi-pulsewebapps-1.0.0.tar.gz --token $(cat /home/ec2-user/.ansible/galaxy_token)
