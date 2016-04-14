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

* lancer :
```
ansible -m ping all
```
qui devrait vous retourner 3 SUCCESS, le bastion et vos machines front et back
