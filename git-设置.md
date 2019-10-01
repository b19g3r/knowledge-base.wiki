## 设置多个 git 账号

- generate and test

```bash
#generate
ssh-keygen -t rsa -b 4096 -C "b19g3r@gmail.com"

#test
ssh -T git@github.com
```

- create file named `.ssh/config ` 

```config
# 配置github.com
Host github.com                 
	HostName github.com
	IdentityFile  C:\Users\b19g3r\.ssh\id_rsa
#   IdentityFile  /home/b19g3r/.ssh/id_rsa
	PreferredAuthentications publickey
	User b19g3r

# gitee 码云
Host gitee.com
	HostName gitee.com
	IdentityFile C:\Users\b19g3r\.ssh\id_rsa_gitee
#   IdentityFile /home/b19g3r/.ssh/id_rsa_gitee
	PreferredAuthentications publickey
	User b19g3r
```

## git proxy

```bash
git config --global http.proxy http://127.0.0.1:1080
git config --global https.proxy https://127.0.0.1:1080

git config --global --unset http.proxy
git config --global --unset https.proxy
```

