LOGIN

This script is to configure login credential and validate the login by executing "aws --profile ..."

```
- mkdir -p ~/.aws 
- echo "${GITLAB_OIDC_TOKEN}" > /tmp/web_identity_token         
- echo -e "..." >> ~/.aws/config
- aws configure set region ap-southeast-1
- aws --profile default sts get-caller-identity 
```