# Training Ansible 

* lancer :
```
git clone https://github.com/WeScale/ansible-starterkit.git ansible-training
cd ansible-training
```

* éditer le fichier `ansible.cfg` et changer la valeur de `inventory` :
```
inventory=./inventories/hosts_<votre numero d'équipe>
```

* éditer le fichier ssh.cfg pour changer le user de connexion au bastion et le chemin vers votre clé privé

* lancer :
```
ansible -m ping all
```
qui devrait vous retourner 3 SUCCESS, le bastion et vos machines front et back
