
Go to Gitlab url : https://docs.gitlab.com/runner/install/windows/
download 64bit exe. Copy exe to dedicated folder. e.g. c:\gitlab-runner
in Gitlab on your project navigate to the setting->CD/CD->Runner
click new project. It will give you the code to run. refer to the screen shot "run the code from gitlab runner"
Execute install and start as shown below. Go to your project in gitlab, you will see the runner is registered.

```
cd C:\GitLab-Runner
.\gitlab-runner.exe install
.\gitlab-runner.exe start
```

Run the code from gitlab runner
![image](https://github.com/user-attachments/assets/dfd3a4d6-e3b9-4b64-b3df-bf774f1577d7)


