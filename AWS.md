# Configure CLI
Run the following commands to install the AWS CLI.
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install -i /usr/local/aws-cli -b /usr/local/bin/
/usr/local/bin/aws --version
aws configure sso
```
Provide the following answers to each prompt when configuring SSO:
```
SSO session name (Recommended): amplify-admin
SSO start URL: <START SESSION URL>
SSO region: <your-region>
SSO registration scopes [sso:account:access]: <leave blank>

The only AWS account available to you is: <your-aws-account-id>
Using the account ID <your-aws-account-id>
The only role available to you is: amplify-policy
Using the role name "amplify-policy"
CLI default client Region [us-east-1]: <your-region>
CLI default output format [None]:

CLI profile name [amplify-policy-<your-aws-account-id>]: default
```
Verify SSO is configured:
```
aws sts get-caller-identity
```

Things to orgainze for NPM:
```
sudo apt install npm
node --version
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
\. "$HOME/.nvm/nvm.sh"
nvm install 22
node -v
nvm current
npm -v
npm create vite@latest llog -- --template react-ts -y
npm install
npm run dev

npm create amplify@latest -y
```