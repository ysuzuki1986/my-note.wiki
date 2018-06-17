# Vagrant Tips
## ansible_local  
ansible_localを使用する場合にinstal_modeがデフォルト(apt)では以下のエラーでゲストOSでのansibleのインストールに失敗した。
```
E: Package 'python-software-properties' has no installation candidate
```
以下のようにinstall_mode = "pip"を指定することでansibleがインストールできた。
```
config.vm.provision "ansible_local" do |ansible|
  ansible.install_mode = "pip"
  ansible.version = "latest"
  ansible.playbook = "{{ playbook path }}"
  ansible.inventory_path = "{{ inventory file path }}"
end
```