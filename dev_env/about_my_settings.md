## 開発環境 - セッティング
### OS
* Ubuntu 18.04 LTS

### Terminal/shell
* byobu  
```$ sudo apt install byobu ```
* zsh  
```
$ sudo apt install zsh
$ chsh
  -> /usr/bin/zsh
$ sudo apt install koh-my-zsh
```

### Editor
* [VS Code](https://www.microsoft.com/ja-jp/dev/products/code-vs.aspx)
  * vscodevim.vim
  * bierner.markdow
  * SFTP  
settings:
Command + p -> ">SFTP:Config"
```
{
    "protocol": "sftp",
    "host": "[host ip]",
    "remotePath": "[destination path on remote host]",
    "username": "[username]",
    "privateKeyPath": "[private key path]",
    "uploadOnSave": true,
    "syncMode": "update",
    "downloadOnOpen": false
}
```


### Tools
* [ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#latest-releases-via-apt-ubuntu)
```
$ sudo apt-get update
$ sudo apt-get install software-properties-common
$ sudo apt-add-repository ppa:ansible/ansible
$ sudo apt-get update
$ sudo apt-get install ansible
```
* [vagrant](https://github.com/ysuzuki1986/my-note/wiki/about_firebase_dev)  
  - boxは以下のものを使用する  
  [bento/ubuntu-18.04(vagrant cloud)](https://app.vagrantup.com/bento/boxes/ubuntu-18.04)  
  - [Vagrant Tips](https://github.com/ysuzuki1986/my-note/wiki/Vagrant-Tips)
* [virtualbox](https://www.virtualbox.org/wiki/Downloads)