
Give ubuntu user access to Docker
```
sudo usermod -aG docker ubuntu
```

Logout and login again. execute below script to test if ubuntu user can access Doker

```
docker ps
```
In order for gitlab to deploy, it need to access ubuntu server and it requires private key. To store private key, you can go to CI/CD -> Variable section. Add a new variable, e.g. called it ssh_private_key and copy entire private key into the value of the variable. For secret value make sure to check Masked radio button. However there is a limittation in Gitlab where the value cannot have whitespace. For private key variable, you shall change the type to file.


